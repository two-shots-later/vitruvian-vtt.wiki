# Overview

When designing this app, we knew that we wanted to support more that just one TTRPG. We wanted to support a large number of TTRPG's with many different systems. We also wanted to have our data be highly queryable, allowing for very custom queries from players to be able to make the experience best for them. So when we sat down to design the data model, we reached for a composable method. We came up with an Entity and Component data model.

Throughout our app, TTRPG data is represented by an entity. **An Entity is a set of one or more components**. In your app, entities describe items, rules, even classes. They are made up by components. **Components are simple types that just carry data**. An example of a component would be the name component. Almost everything in a ruleset has a name, even some rules. All of the entities that portray those things would have a "Name" component.

## Type Safety throughout the tech stack

Our app made with Tuari, that means that we have a rust backend and a typescript front end. To make sure these component and entity types stay consistent throughout the project, we define all of these types in rust and use `ts-rs` to translate them. There are a couple exceptions, like Entities have a special generator for it's type. All of this is done in the `src-types` folder, which is a sub crate of our main tauri crate.

If you need to add a new component, you **must** do it in that crate. You then must add your new component(s) in the `list_types!()` macro in the `lib.rs` file of that crate. If you need help, reach out to one of the core maintainers or look at some of the other components listed in the `lib.rs` file for good examples.

## Components

Lets from the ground up. Components are simply structs in programming terms, as they carry nothing but data. Each Components represents an aspect of the entity that they make up. Here is what they look like in our code:

```rust
#[derive(TS, Deserialize, Serialize, Clone)]
pub struct Name(pub String);
impl ComponentMarker for Name {}
```
> Note for now, they all must derive `TS`, `Deserialize`, `Serialize` and also must impl `ComponentMarker`. In the future, we will write a derive macro to easy this implementation.

After the main tauri project crate builds, this type should appear on the typescript side:

```typescript
export type Name = string;
```

## Entities

As stated earlier, entities are groups of components. Thats it, there is nothing else special about them. Each entity

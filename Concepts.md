However, here are some core concepts you should understand when working with **simple-gpui**.

## 1. Components

In **gpui**, UI is built from **components**, which are Rust `struct`s implementing specific rendering traits. There are two types of components:

| Kind      | Trait        | Characteristics                                  | Usage                           |
| --------- | ------------ | ------------------------------------------------ | ------------------------------- |
| Stateful  | `Render`     | Can store state, listen to events, and re-render | Use as `Entity<YourComponent>`  |
| Stateless | `RenderOnce` | Rendered only once; no internal reactivity       | Use as `YourComponent` directly |

### 1.1 Stateful Components (`Render`)

Stateful components:

* Maintain internal state
* Can subscribe to events
* Can trigger re-renders
* Participate in reactive updates

They must be wrapped in `Entity<T>` to be managed by gpui's reactive system.

If your component:

* Needs to respond to input
* Observes other state
* Emits or receives events

→ It should implement `Render` and be wrapped in `Entity`.

---

### 1.2 Stateless Components (`RenderOnce`)

Stateless components:

* Are rendered only once
* Do not observe state
* Do not subscribe to events
* Cannot trigger re-render

They are ideal for:

* Static layout blocks
* Pure visual components
* Performance-sensitive rendering

Use `RenderOnce` when you want a lightweight component with zero reactive overhead.

---

## 2. Entities

### 2.1 What is an Entity?

An `Entity<T>` is gpui’s core state container.

It:

* Stores component state
* Enables subscriptions
* Drives reactivity
* Integrates into the render lifecycle

Only values wrapped in `Entity<T>` can be observed or subscribed.

### 2.2 Important Rule

> If something needs to be reactive, it must live inside `Entity<T>`.

If it's not in an `Entity`, it cannot:

* Trigger re-renders
* Be subscribed to
* Emit reactive events

---

## 3. Globals

### 3.1 What Are Globals?

Globals are application-wide state managed separately from component entities.

They:

* Live in a global state registry
* Are accessed via `cx.global::<T>()`
* Must implement the `Global` trait

### 3.2 When to Use Globals

Use globals for:

* Application configuration
* Shared app-level state
* Global routing state
* Cross-component communication

Avoid storing local component state in globals.

---

## 4. Reactivity System

simple-gpui provides three macros to make components reactive:

| Target            | Macro           |
| ----------------- | --------------- |
| Global state      | `observe!`      |
| `Entity<T>`       | `subscribe!`    |
| `Entity<Emitter>` | `subscribe_in!` |
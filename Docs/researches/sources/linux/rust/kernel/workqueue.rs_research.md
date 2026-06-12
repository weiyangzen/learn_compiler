# Research: sources/linux/rust/kernel/workqueue.rs

## Purpose
This file implements Rust abstractions for Linux workqueues. It supports raw work items, safe embedded `Work` and `DelayedWork` fields, multiple work fields via const-generic IDs, closure spawning, and standard system workqueue accessors.

## Important APIs/data structures
`Queue` wraps `struct workqueue_struct`. `RawWorkItem` and `RawDelayedWorkItem` define low-level enqueue contracts. `WorkItemPointer` bridges pointer owner types to C work callbacks. `WorkItem` is the user-facing trait for runnable work. `Work<T, ID>` wraps `work_struct`; `DelayedWork<T, ID>` wraps `delayed_work`. `HasWork` and `HasDelayedWork`, normally implemented by macros, map containing structs to embedded work fields.

## Control flow
`Queue::enqueue` and `enqueue_delayed` call the raw item's `__enqueue` with closures invoking `queue_work_on` or `queue_delayed_work_on`. `Work::new` initializes a `work_struct` with the pointer type's callback. `DelayedWork::new` initializes both embedded work and timer. Pointer implementations for `Arc<T>`, `ARef<T>`, and `Pin<KBox<T>>` convert owners to raw pointers during enqueue and reconstruct ownership in the C callback before calling `T::run`.

## Dependencies
The file depends on allocation, `Arc`, `ARef`, `AlwaysRefCounted`, lock-class keys, jiffies, `Opaque`, pin-init, container-of macros, C workqueue bindings, and standard system workqueue globals.

## Integration points
Client structs embed `Work<Self, ID>` or `DelayedWork<Self, ID>`, use `impl_has_work!` or `impl_has_delayed_work!`, implement `WorkItem`, and enqueue through a `Queue`. `try_spawn` boxes a one-shot closure and enqueues it as normal work. Accessors expose system, high-priority, long, unbound, freezable, power-efficient, and bottom-half workqueues.

## Risks
The raw traits are unsafe because queued C work may outlive the enqueue call. Correctness depends on owner conversion balancing: successful enqueue leaks ownership until callback, failed enqueue restores it. `Pin<KBox<T>>` enqueue assumes exclusive ownership, so queue failure is marked unreachable. Delayed work requires that the `work_struct` pointer actually be the `work` field inside a valid `delayed_work`.

## Test/build signals
Examples cover `Arc` work, multiple work fields, and delayed work. Build requires workqueue/timer bindings and system workqueue globals. Runtime tests should cover duplicate enqueue failure for refcounted owners, delayed scheduling, callback ownership recovery, closure spawning, and each queue accessor compiling against the expected symbol.

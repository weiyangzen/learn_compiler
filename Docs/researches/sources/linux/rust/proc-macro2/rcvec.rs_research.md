# Research: sources/linux/rust/proc-macro2/rcvec.rs

## Purpose
This file provides a small copy-on-write vector abstraction used by the fallback token implementation to share token storage cheaply while still supporting mutation.

## Important APIs/data structures
`RcVec<T>` wraps `Rc<Vec<T>>`. `RcVecBuilder<T>` owns a mutable `Vec<T>` before sharing. `RcVecMut<'a, T>` is a mutable view into a vector. `RcVecIntoIter<T>` wraps `vec::IntoIter<T>`. Important methods include `RcVec::make_mut`, `RcVec::get_mut`, `RcVec::make_owned`, builder `push`, `extend`, `build`, and mutable `take`.

## Control flow
Construction accumulates elements in `RcVecBuilder`, then `build` wraps them in `Rc`. Mutation either uses `Rc::make_mut` to clone on write or `Rc::get_mut` to mutate only uniquely-owned storage. `make_owned` consumes the shared value, taking the vector if unique or cloning otherwise.

## Dependencies
The file uses `alloc::rc::Rc`, `alloc::vec`, `core::mem`, `core::slice`, and `core::panic::RefUnwindSafe`.

## Integration points
Fallback token streams and groups can store token sequences in `RcVec` so cloning a `TokenStream` is cheap, while builders and `Extend` paths can still append efficiently.

## Risks
This abstraction is single-threaded because it uses `Rc`, matching proc-macro2 auto-trait expectations. Mutating through `make_mut` can clone the whole vector, so hot mutation paths should prefer builder ownership when possible.

## Test/build signals
No local tests exist. Correctness is exercised by fallback token stream cloning, iteration, and extension behavior throughout `proc-macro2`, `quote`, and `syn`.

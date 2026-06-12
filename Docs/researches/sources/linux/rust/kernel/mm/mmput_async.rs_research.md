# Research: sources/linux/rust/kernel/mm/mmput_async.rs

## Purpose
This file provides an `MmWithUser` variant whose refcount destructor uses `mmput_async`. It exists so an `ARef` to an mm with non-zero users can be dropped from atomic context.

## Important APIs/data structures
`MmWithUserAsync` is a transparent wrapper around `MmWithUser`. It implements `AlwaysRefCounted` using `mmget` for increments and `mmput_async` for decrements. `MmWithUser::into_mmput_async` converts an `ARef<MmWithUser>` into `ARef<MmWithUserAsync>` without changing the underlying pointer.

## Control flow
Callers first obtain an `ARef<MmWithUser>` through normal mm APIs, then call `into_mmput_async`. The conversion consumes the original `ARef`, extracts its raw non-null pointer, casts it to the async wrapper type, and reconstructs `ARef`. Later drops invoke `mmput_async` instead of `mmput`.

## Dependencies
The implementation is gated by `#![cfg(CONFIG_MMU)]`. It depends on `bindings::{mmget, mmput_async}`, `mm::MmWithUser`, and `sync::aref::{ARef, AlwaysRefCounted}`.

## Integration points
`mm.rs` re-exports `MmWithUserAsync` when `CONFIG_MMU` is set. Code that may release the mm reference in atomic context should convert to this wrapper before crossing into that context.

## Risks
The wrapper has the same layout and logical invariants as `MmWithUser`; the conversion relies on that transparent layout compatibility. It is not a general way to make all mm operations atomic-context-safe, only the refcount drop path.

## Test/build signals
Build coverage requires `CONFIG_MMU` and available `mmput_async` binding. The critical compile-time signal is successful implementation of `AlwaysRefCounted` and the pointer cast inside `into_mmput_async`.

# Research: sources/linux/scripts/atomic/gen-rust-atomic-helpers.sh

## Purpose

`gen-rust-atomic-helpers.sh` generates C helper functions for Rust code to call Linux atomic APIs through exported `__rust_helper` wrappers.

## Important APIs and Data Structures

- Sources `atomic-tbl.sh` for return type, parameter, argument, and variant generation.
- `gen_proto_order_variant()` emits a `rust_helper_<atomic operation>()` wrapper for each requested atomic operation variant.
- Generated helpers cover `atomic`/`int` and `atomic64`/`s64`, but not `atomic_long`.

## Control Flow

The script prints a generated C prologue, include guard, and `<linux/atomic.h>`, then reads each non-comment row of `atomics.tbl`. It calls `gen_proto()` twice per row, once for `atomic` and once for `atomic64`, letting the shared metadata logic expand fetch/return and memory-order variants. Each generated helper simply returns or calls the corresponding public atomic API.

## Dependencies

It depends on `atomic-tbl.sh`, `atomics.tbl`, public Linux atomic APIs, and the Rust helper build convention that provides `__rust_helper`. The output is generated into `rust/helpers/atomic.c` by `gen-atomics.sh`.

## Integration Points

The generated C functions bridge Rust kernel code to C atomic primitives while preserving the C-side instrumentation and memory ordering exposed by the public atomic APIs.

## Risks

Generated wrappers must use the public atomic names, not raw names, so instrumentation and ordering semantics remain intact. Rust FFI consumers depend on stable helper names and signatures derived from `atomics.tbl`; metadata changes can alter the helper ABI. Missing `atomic64` support in a build configuration must be handled by the normal kernel atomic include stack.

## Test and Build Signals

Signals include successful generation of `rust/helpers/atomic.c`, Rust-enabled kernel builds resolving all helper symbols, and atomic Rust abstractions matching the behavior of equivalent C atomic calls.

# Research: sources/linux/rust/helpers/helpers.c

## Purpose
This aggregate C translation unit collects all Rust helper wrappers around kernel C macros and inline functions. It exists because Rust/bindgen cannot call non-trivial C macros or inlined C functions directly.

## Important APIs/Data Structures
The file defines `__rust_helper` differently for bindgen and real C compilation, then includes every helper implementation file in alphabetical subsystem order: atomics, barriers, devices, DMA, DRM, MM, locking, task, time, uaccess, workqueues, xarray, and others.

## Control Flow
There is no independent runtime control flow. Including each `.c` file makes its `rust_helper_*` wrappers appear in one helper translation unit. For real compilation, helpers are forced inline with `__always_inline`; for bindgen, `inline` is omitted so bindgen can see declarations.

## Dependencies
It depends on `<linux/compiler_types.h>` and every included helper source in this batch. The Makefile uses it both for bindgen helper generation and for compiling `helpers.o` or LLVM bitcode in inline-helper mode.

## Integration Points
`bindings_helpers_generated.rs` is generated from this file with only `rust_helper_.*` allowlisted. Rust kernel abstractions call those generated helper functions under shorter Rust names after Makefile post-processing.

## Risks
Because it includes many `.c` files directly, include order and macro state matter. New helpers must be safe for both bindgen parsing and real compilation. The forced inline rationale depends on LLVM accepting cross-language inlining despite C/Rust attribute differences.

## Test/Build Signals
Successful signals are generated helper bindings, compiled `helpers.o` or helper bitcode, and downstream Rust code linking against helper symbols. Missing prototypes are intentionally suppressed in the Makefile for this translation unit.

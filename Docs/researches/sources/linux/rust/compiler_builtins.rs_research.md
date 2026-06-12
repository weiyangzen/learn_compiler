# Research: sources/linux/rust/compiler_builtins.rs

## Purpose
This crate provides a minimal in-kernel substitute for Rust `compiler_builtins`. Instead of linking the full upstream compiler-builtins/LLVM compiler-rt implementation, it defines only the compiler intrinsic symbols the kernel Rust build currently needs to satisfy, and makes unsupported use panic.

## Important APIs/Data Structures
The `define_panicking_intrinsics!` macro exports `__rust*` symbols for floating-point, 128-bit integer, and selected ARM EABI intrinsics. Exported names include redirected forms of operations such as `__addsf3`, `__muldf3`, `__multi3`, `__udivti3`, and ARM-specific `__aeabi_*` symbols.

## Control Flow
There is no normal runtime path expected. If any exported intrinsic is actually called, the generated extern function panics with a message indicating that the forbidden feature, such as floating point or 128-bit arithmetic, should not be used.

## Dependencies
It uses nightly/internal Rust features `compiler_builtins`, `#![compiler_builtins]`, `#![no_builtins]`, and `#![no_std]`. Kbuild weakens or strips symbols and coordinates the intrinsic list through `redirect-intrinsics` in `rust/Makefile`.

## Integration Points
`compiler_builtins.o` sits early in the Rust crate build chain and is a prerequisite for `ffi.o`, `build_error.o`, `pin_init.o`, and other Rust objects. The symbol redirection in `core.o` maps compiler-emitted intrinsics to these `__rust*` names.

## Risks
The intrinsic list must stay synchronized with the Makefile redirection list. Missing intrinsics cause link failures; unexpectedly reachable intrinsics indicate forbidden Rust code generation such as floating point or 128-bit operations and will panic. Architecture-specific cfgs need review when adding Rust support for another architecture.

## Test/Build Signals
Successful build of `compiler_builtins.o` and downstream Rust objects is the main signal. Link errors around `__rust*` symbols or runtime panics from these functions are direct indicators of forbidden codegen or list drift.

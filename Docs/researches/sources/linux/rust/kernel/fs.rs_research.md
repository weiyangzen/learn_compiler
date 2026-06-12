# Research: sources/linux/rust/kernel/fs.rs

## Purpose
This file is the top-level Rust filesystem module shim. It declares submodules and re-exports the main file and asynchronous I/O callback wrappers.

## Important APIs and Data Structures
- `pub mod file` contains open file and file descriptor abstractions.
- `pub use self::file::{File, LocalFile}` makes the primary file wrappers available as `kernel::fs::File` and `kernel::fs::LocalFile`.
- `mod kiocb` and `pub use self::kiocb::Kiocb` expose the kernel I/O callback wrapper while keeping the module private.

## Control Flow
There is no runtime control flow. The file controls namespace layout and public visibility for filesystem-related Rust wrappers.

## Dependencies
It depends directly only on sibling modules `file` and `kiocb`, which in turn bind to `include/linux/fs.h` and related file APIs.

## Integration Points
Driver or filesystem code imports `kernel::fs::File`, `LocalFile`, and `Kiocb` through this module. It is also a stable namespace boundary for future filesystem abstractions.

## Risks
Because this file is purely organizational, the main risk is API visibility drift: moving `kiocb` between private and public module visibility or changing re-exports could break downstream imports.

## Test/Build Signals
Build signals are simple module resolution and re-export checks. There are no local tests or runtime behavior.

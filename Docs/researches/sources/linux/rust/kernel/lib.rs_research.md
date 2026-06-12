# Research: sources/linux/rust/kernel/lib.rs

## Purpose
This is the root of the Rust `kernel` crate. It defines the module surface exported to Rust kernel code, core module initialization traits, panic handling, and low-level utility macros used by other Rust abstractions.

## Important APIs/data structures
The crate is `#![no_std]` and enables Rust features needed by kernel abstractions. It exports many modules, including the files in this work item: `irq`, `jump_label`, `kunit`, `list`, `maple_tree`, `miscdevice`, `mm`, `module_param`, `net`, and `num`. `Module` and `InPlaceModule` define module initialization contracts. `ModuleMetadata` exposes module names. `ThisModule` wraps the C `struct module` pointer. `container_of!`, `assert_same_type`, `concat_literals!`, `asm!`, and `file_from_location` are shared utility APIs.

## Control flow
The module traits are invoked by generated module code: `Module::init` returns an initialized module value, while `InPlaceModule::init` uses pin-init to construct in place. The blanket `InPlaceModule for T: Module` writes the result of `Module::init` into the provided slot. The panic handler logs the panic and calls `BUG()`.

## Dependencies
This file depends on generated `bindings`, `macros`, `uapi`, `ffi`, the pin-init crate, core panic location APIs, and conditional compilation from kernel config symbols.

## Integration points
Every Rust kernel module and abstraction imports this crate. `container_of!` is used by intrusive structures such as `list`. The `asm!` wrapper is used by `jump_label`. `ThisModule` is passed into driver registration paths such as PHY registration.

## Risks
The root module is a global compatibility boundary: cfg mistakes can hide or expose modules incorrectly. `container_of!` requires same-allocation pointer provenance, and misuse can produce invalid container pointers. The panic handler is terminal and assumes kernel `BUG()` semantics.

## Test/build signals
A compile-time error fires if `CONFIG_RUST` is missing. Feature gates are tied to specific compiler capabilities, including conditional `file_with_nul`. Build success of this file is a broad signal that generated bindings, cfg symbols, module declarations, and core utility macros are coherent.

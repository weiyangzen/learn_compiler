# Research: sources/linux/rust/Makefile

## Purpose
This Makefile is the Kbuild orchestration point for Rust support in the kernel tree. It builds Rust core crates, generated bindings, helper glue, proc-macro dependencies, documentation, doctests, test crates, Rust symbol export headers, and optional inline helper bitcode.

## Important APIs/Data Structures
The key build outputs are `core.o`, `compiler_builtins.o`, `ffi.o`, `bindings.o`, `pin_init.o`, `kernel.o`, `uapi.o`, `build_error.o`, `exports.o`, generated binding files, and generated export headers. It defines Rust crate flag groups such as `core-cfgs`, `proc_macro2-cfgs`, `quote-cfgs`, `syn-cfgs`, `pin_init-cfgs`, and `pin_init_internal-cfgs`. Command templates include `cmd_rustdoc`, `cmd_rustc_test_library`, `cmd_rustdoc_test`, `cmd_bindgen`, `cmd_rust_helper`, `cmd_exports`, `cmd_rustc_procmacrolibrary`, `cmd_rustc_procmacro`, and `cmd_rustc_library`.

## Control Flow
When `CONFIG_RUST` is enabled, Kbuild computes host and target Rust toolchain properties, builds proc-macro support libraries, generates bindgen output from helper headers, compiles C helper glue either as `helpers.o` or LLVM bitcode for inline helper mode, compiles Rust libraries with kernel flags and a null sysroot, and emits export headers from defined symbols. Documentation and test targets follow separate rustdoc/rustc command templates but reuse the same crate dependency graph. Optional generated assembly snippets are added for jump labels and BUG support.

## Dependencies
The file depends on Kbuild variables, `RUSTC`, `RUSTDOC`, `BINDGEN`, `LLVM_LINK`, `NM`, `OBJCOPY`, `HOSTCC`, compiler configuration symbols, generated rustc cfg files, bindgen parameter files, Rust library source, and scripts such as `generate_rust_analyzer.py`, `rustdoc_test_builder`, and `gendwarfksyms`. It also depends on the C helper source aggregate `helpers/helpers.c` and the Rust source crates under `rust/`.

## Integration Points
It integrates Rust crates into normal kernel object linkage through `obj-$(CONFIG_RUST)` and `always-$(CONFIG_RUST)`. It feeds bindgen-generated ABI into `rust/bindings/lib.rs`, emits exported GPL-only symbols consumed by loadable Rust modules, links helper bitcode into Rust objects when `CONFIG_RUST_INLINE_HELPERS` is set, and provides developer-facing targets for `rustdoc`, `rusttest`, and `rust-analyzer`.

## Risks
This file is sensitive to toolchain version drift and architecture-specific flags. Bindgen flag filtering must keep libclang compatible with GCC-style kernel flags without changing ABI assumptions. Rust symbol export generation depends on symbol naming, v0 mangling, and filtering of sanitizer/CFI artifacts. The intrinsic redirection list must remain synchronized with `compiler_builtins.rs`; otherwise unresolved compiler intrinsics or accidental floating-point/128-bit usage can appear. Inline helper mode also has risk around LLVM bitcode compatibility and C/Rust inlining attributes.

## Test/Build Signals
Successful signals include generated `bindings_generated.rs`, `bindings_helpers_generated.rs`, `uapi_generated.rs`, `exports_*_generated.h`, Rust object files, and optional helper bitcode. Developer checks include `make rustdoc`, `make rusttest`, `make rust-analyzer`, normal `CONFIG_RUST=y` builds, module builds that consume exported Rust symbols, and modversion/gendwarfksyms output when enabled.

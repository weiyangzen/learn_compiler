# Research: sources/linux/rust/exports.c

## Purpose
This C file exports Rust-generated symbols to kernel modules using normal Linux `EXPORT_SYMBOL_GPL` machinery. It is a bridge around the fact that Rust source cannot directly invoke the C export macros for mangled Rust symbols.

## Important APIs/Data Structures
The key macro is `EXPORT_SYMBOL_RUST_GPL(sym)`, which declares `extern int sym` and exports it GPL-only. The file includes generated export headers for core, bindings, kernel, and optionally helpers. It conditionally exports `rust_build_error` under `CONFIG_RUST_BUILD_ASSERT_ALLOW`.

## Control Flow
The file has no runtime control flow. At compile/link time, generated headers expand to export declarations for symbols discovered from Rust object files by the Makefile's `cmd_exports` rule.

## Dependencies
It depends on `<linux/export.h>`, generated `exports_core_generated.h`, `exports_bindings_generated.h`, `exports_kernel_generated.h`, and, when helpers are not inlined, `exports_helpers_generated.h`. It also depends on Rust v0 symbol names being valid C identifiers.

## Integration Points
The resulting `exports.o` is linked into the Rust support objects, allowing loadable Rust modules to resolve monomorphized/generic/inlined Rust symbols emitted in core kernel Rust crates.

## Risks
Exporting too broad a surface can expose internal Rust implementation details, while exporting too little breaks modules due to Rust codegen placement. Generated symbol filtering must avoid CFI, sanitizer, and prefix artifacts. All exports are GPL-only to avoid accidentally exposing GPL-only kernel functionality under weaker terms.

## Test/Build Signals
Signals include successful generation of export headers, successful `exports.o` compilation, and Rust module linkage without unresolved symbols. Modversion builds also exercise symbol versioning interactions, though this file disables gendwarfksyms for `exports.o` to avoid conflicts.

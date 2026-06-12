# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-verify/src/lib.rs

## Purpose
This proc-macro crate walks `core_arch` source files, extracts public unsafe intrinsic functions plus metadata from their signatures and attributes, and emits static `Function` tables that verification tests consume.

## Important APIs/Data Structures
- Proc macros `x86_functions!`, `arm_functions!`, and `mips_functions!`.
- `functions(input, dirs) -> TokenStream`.
- Source collectors `walk`, `to_type`, `extract_path_ident`.
- Attribute parsers `find_instrs`, `find_target_feature`, `find_required_const`.
- `RustcArgsRequiredConst` parser.

## Control Flow
A proc macro calls `functions`, which computes the repo root, recursively parses Rust files from selected source directories with `syn`, and extracts top-level or inline-module functions. It separately gathers test function names beginning with `test_` so each exported intrinsic record knows whether a runtime test exists. It then filters to `pub unsafe fn` items, converts each argument and return type to a static verification `Type` token, pulls instruction expectations from `cfg_attr(assert_instr(...))`, reads `#[target_feature(enable = ...)]`, parses `#[rustc_args_required_const]`, and emits a static slice assignment of `Function` records.

## Dependencies
- `syn`, `quote`, `proc_macro2`, and `proc_macro`.
- Standard filesystem and file-reading APIs.

## Integration Points
The verification tests for x86, ARM, and MIPS each declare a local `Function` struct layout that matches the tokens emitted here. This proc-macro is the bridge between handwritten intrinsic definitions in `core_arch` and vendor reference datasets.

## Risks
- Type conversion is a large handwritten mapping table and will panic on unsupported signatures.
- The proc macro assumes simple path forms and limited nesting.
- Attribute parsing for `assert_instr` is custom and somewhat fragile.

## Test/Build Signals
The source explicitly treats missing runtime tests as a first-class property, which downstream verification tests report. The build script complements this file by registering source directories for Cargo reruns.

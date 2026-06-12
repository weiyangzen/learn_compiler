# Research: sources/llvm-project/lldb/test/API/lang/rust/enum-variant-same-name/main.yaml

## Purpose

This file is the checked-in ELF64 YAML object fixture for the Rust enum variant same-name test. It captures the compiled form of `main.rs`, including object sections, Rust-mangled symbols, relocations, and DWARF needed for LLDB to inspect `ENUM_INSTANCE`.

## Important APIs and Data Structures

The top-level structure is LLVM YAML for an ELF relocatable object. Important entries include `.rodata._ZN4main13ENUM_INSTANCE...` with payload content `0A`, `.debug_info`, `.debug_abbrev`, `.debug_line`, `.debug_str`, `.symtab`, and relocation sections tying debug metadata to symbols. The `debug_str` table includes `ENUM_INSTANCE` and its mangled symbol, allowing LLDB global lookup and type reconstruction.

## Control Flow

The fixture is not executed by the test. `TestRustEnumVariantSameName.py` converts it to `main.o` with `yaml2obj`, creates an LLDB target, looks up `ENUM_INSTANCE`, and inspects static data. The included `.text` sections make the object structurally complete but are incidental for the enum assertion.

## Dependencies

The fixture depends on LLVM `yaml2obj` syntax, ELF64 little-endian x86-64 conventions, Rust compiler DWARF output, and LLDB's ability to parse Rust type metadata from object files. It also depends on symbol and debug string consistency across sections.

## Integration Points

This YAML integrates directly with the Python API test in the same directory. It is the stable build artifact used instead of invoking `rustc` at test time, and it provides the global variable and debug info consumed by `RustEnumValue`.

## Risks

The object is tied to a particular compiler/debug-info shape. If LLDB's Rust enum support evolves, the fixture may stop matching current compiler output or may mask regressions in newer DWARF forms. Manual changes are risky because section content, relocation offsets, and debug strings must remain synchronized.

## Test and Build Signals

Healthy signals are successful `yaml2obj main.yaml -o main.o`, successful LLDB target creation, exactly one global variable named `ENUM_INSTANCE`, active variant display as `main::A::A`, and a nested payload byte of `10`.

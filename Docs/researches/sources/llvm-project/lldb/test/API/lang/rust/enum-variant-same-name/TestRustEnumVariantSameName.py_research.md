# Research: sources/llvm-project/lldb/test/API/lang/rust/enum-variant-same-name/TestRustEnumVariantSameName.py

## Purpose

This LLDB API test verifies that LLDB recognizes the active Rust enum variant when nested enum variants share the same source-level name. The specific case is `A::A(B::B(10))`, where both enum type and variant naming can make debugger presentation ambiguous.

## Important APIs and Data Structures

The test class `TestRustEnumStructs` derives from `TestBase`. It uses `self.yaml2obj` to convert `main.yaml` into `main.o`, `self.dbg.CreateTarget` to load the object, and `FindGlobalVariables` to locate `ENUM_INSTANCE`. It wraps the returned `SBValue` in `RustEnumValue` and uses `getCurrentValue`, `GetType().GetDisplayTypeName`, `GetChildAtIndex`, `GetData().GetUnsignedInt8`, and `SBError` for assertions.

## Control Flow

`setUp()` builds the object fixture from YAML and creates an LLDB target. `getFromGlobal()` performs a one-result global lookup and returns a `RustEnumValue` wrapper. `test_enum_instance()` reads `ENUM_INSTANCE`, asserts the active outer variant type is `main::A::A`, wraps the first payload child as another Rust enum, then asserts the nested `B::B` payload byte is `10`.

## Dependencies

The test depends on LLDB's Python test framework, `main.yaml`, the local `RustEnumValue.py` helper, LLVM `yaml2obj` support, and a Rust enum DWARF shape matching the helper's assumptions. It imports `logging` but does not use it.

## Integration Points

This file is the executable test entry point for the `enum-variant-same-name` fixture. It integrates the YAML object fixture, the Rust enum traversal helper, and LLDB global-variable/type APIs to cover a Rust-language debugger behavior.

## Risks

The test is sensitive to debug-info structure and generated type display names. If LLDB changes Rust display naming from `main::A::A` or changes enum synthetic children, the assertion may fail for presentation reasons. Since it tests an object fixture rather than recompiling `main.rs`, it may not detect new `rustc` output changes until the fixture is regenerated.

## Test and Build Signals

A passing run means `yaml2obj` can materialize `main.o`, LLDB can find exactly one `ENUM_INSTANCE`, the active outer variant is displayed as `main::A::A`, and the nested payload data reads back as unsigned byte `10`.

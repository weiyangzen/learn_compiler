# Research: sources/llvm-project/lldb/test/API/lang/rust/enum-structs/main.yaml

## Purpose

This file is an `obj2yaml` ELF64 relocatable object fixture used by LLDB Rust enum tests. It preserves compiler-generated code, data, symbols, relocations, and DWARF for a Rust program that exercises many enum layouts, including C-like enums, tuple variants, mixed variants, niche-optimized enums, and direct 128-bit tags.

## Important APIs and Data Structures

The top-level data structure is YAML for an ELF object: `FileHeader`, `Sections`, relocation sections, a symbol table, and `DWARF` string/debug sections. Important static data sections include `CLIKE_DEFAULT_*`, `CLIKE_U8_*`, `CLIKE_U32_*`, `ENUM_WITH_TUPLES_*`, `MIXED_ENUM_*`, `NICHE_W_FIELDS_*`, and `DIRECT_TAG_128_*`. The fixture also contains `.debug_info`, `.debug_abbrev`, `.debug_line`, `.debug_str`, and `.debug_gdb_scripts` so LLDB can reconstruct Rust type information without invoking `rustc` during the test.

## Control Flow

There is no source-level runtime control flow in the YAML fixture itself. Test control flow consumes it by running `yaml2obj` to materialize `main.o`, creating an LLDB target from that object, and inspecting global variables and type layouts. The encoded `.text._ZN4main4main...` and `.text.main` sections exist to make the object look like a real Rust compilation unit, but the enum-test value comes from global data and DWARF rather than executing the program.

## Dependencies

The fixture depends on LLVM's YAML object format, `yaml2obj`, ELF64 little-endian x86-64 conventions, Rust symbol mangling, and DWARF sections emitted by a specific Rust compiler/debug-info shape. It is consumed by LLDB's API test harness and by Rust enum value/type decoding logic in LLDB.

## Integration Points

This file integrates with LLDB tests under `lldb/test/API/lang/rust/enum-structs`. It provides stable object contents for tests that need Rust enum DWARF while avoiding a live Rust compiler dependency. Symbol and section names are the bridge between LLDB global-variable lookup, debug-info type reconstruction, and the raw bytes representing each enum instance.

## Risks

The biggest risk is fixture drift: Rust compiler DWARF or enum-layout changes can make the YAML no longer representative of current output, while LLDB behavior may still pass against an outdated object. The file is large and opaque, so manual edits can corrupt relocation offsets, symbol references, or debug string indices. Because the object is x86-64, it does not cover target-specific behavior on other architectures.

## Test and Build Signals

A useful signal is that `yaml2obj main.yaml -o main.o` succeeds and LLDB can create a target from the result. Downstream test success depends on LLDB finding the named Rust globals, reconstructing variant/member names, and reading expected bytes from the static data sections.

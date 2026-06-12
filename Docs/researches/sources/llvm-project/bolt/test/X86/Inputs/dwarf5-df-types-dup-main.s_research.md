# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-types-dup-main.s

## Purpose

This main fixture is the split-DWARF partner for BOLT's duplicate type-unit and DWP-input tests. It models a simple `main.cpp` with local `Foo2` and `Foo2a` variables and emits DWARF v5 type units without the type-unit `DW_AT_comp_dir`/`DW_AT_dwo_name` metadata used by the debug-names variant.

## Important APIs/Data Structures

- Text symbol `main` is the executable entry point.
- `.debug_info.dwo` begins with type units for `Foo2` and `Foo2a`, identified by signatures `5322170643381124694` and `1175092228111723119`.
- The DWO compile unit contains `main`, formal parameters `argc` and `argv`, locals `f2` and `f3`, base and pointer types, and declaration DIEs referencing type-unit signatures.
- The skeleton `.debug_info` unit carries `DW_AT_dwo_name` `main.dwo`, `DW_AT_low_pc`, `DW_AT_high_pc`, and `DW_AT_addr_base`.
- `.debug_str_offsets.dwo`, `.debug_abbrev.dwo`, `.debug_line.dwo`, and `.debug_addr` provide the split-DWARF backing data.

## Control Flow

The machine code for `main` creates a stack frame, saves arguments, returns zero, and exits. The debug-data flow is more important: the main DWO contributes type units and one compile unit, then BOLT must emit rewritten DWO output that preserves those type units and their references when a `.dwp` aggregate is present.

## Dependencies

This fixture depends on LLVM MC, DWARF v5 split DWARF, type-unit signatures, x86-64 ELF, and `llvm-dwp` in the DWP-input test. It is linked with `dwarf5-df-types-dup-helper.s`, then a `.dwp` file is generated before BOLT rewrites debug sections.

## Integration Points

The file is used by `dwarf5-df-types-dup-dwp-input.test` as the main CU. It integrates with BOLT's split-DWARF reader, `.dwp` discovery, duplicate type-unit processing, DWO emission, and verification that each rewritten DWO gets its own compile unit plus the complete set of needed type units.

## Risks

The main risks are missing or duplicated type units in rewritten DWO output and incorrect association between the main compile unit and type signatures shared with the helper. Because this variant lacks type-unit DWO-name metadata, BOLT must not rely on those attributes to route or rewrite type units.

## Test/Build Signals

The test assembles main and helper objects, links them, builds `main.exe.dwp` with `llvm-dwp`, runs `llvm-bolt --update-debug-sections`, and dumps `main.dwo.dwo`. Expected output includes the three relevant type signatures and exactly one compile unit with the main DWO ID, with no second compile unit accidentally included.

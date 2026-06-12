# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-types-dwarf5-main.s

## Purpose
This fixture encodes a `main` translation unit with two C++ structures, DWARF v4 `.debug_types` type units, and DWARF5-style support sections in nearby tests. Its role is to exercise type-signature references from normal compile-unit DIEs to separate type-unit contributions.

## Important APIs/Data Structures
The executable API is `main`. The main data structures are two `.debug_types` COMDAT units: one for `Foo` with three `char *` members and signature `7448148824980338162`, and one for `Foo2` with two `char *` members and signature `5322170643381124694`. The compile unit in `.debug_info` contains a `main` subprogram, formal parameters `argc` and `argv`, local variables `f` and `f2`, pointer/base types, and declaration DIEs that carry `DW_AT_signature` references to the type units.

## Control Flow
Runtime control flow is straight-line stack-frame code that copies selected `argv[argc + n]` values into local structure storage and returns zero. Debug-info control flow first defines reusable type units, then describes the `main` CU and points local variables at signature-based declarations for `Foo` and `Foo2`.

## Dependencies
The file depends on DWARF v4 type-unit layout in `.debug_types`, COMDAT section groups keyed by type signature, `.debug_abbrev`, `.debug_info`, `.debug_str`, and `.debug_line`. It also depends on C++ ABI naming only minimally because the exported function is plain `main`.

## Integration Points
BOLT must preserve or rewrite references between compile units and `.debug_types` while relocating `main`. This file integrates with type-unit preservation, DIE reference rewriting, string-table preservation, and line-table updates for local variables whose concrete types live outside the CU.

## Risks
Type signatures are content-derived contracts; changing the type DIE while keeping the old signature would create misleading test data. Another risk is losing the COMDAT grouping around `.debug_types`, which can alter linker behavior. Since variables refer to declaration DIEs by signature rather than direct type definitions, consumers will fail if signature references are dropped.

## Test/Build Signals
Signals are successful assembly and `llvm-dwarfdump --debug-types --debug-info` showing two type units plus a CU with `f` and `f2` referring to those signatures. A BOLT test should verify that rewritten debug info still resolves `Foo` and `Foo2` from `main`.

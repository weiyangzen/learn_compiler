# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-types-main.s

## Purpose
This is the core DWARF v4 `.debug_types` main-function fixture. It encodes a small `main` using structures `Foo` and `Foo2` so BOLT tests can verify preservation and rewriting of type units referenced from a compile unit.

## Important APIs/Data Structures
The executable symbol is `main`. The type data consists of `.debug_types` COMDAT units for `Foo` with signature `7448148824980338162` and `Foo2` with signature `5322170643381124694`. The CU contains a `main` subprogram, formal parameters `argc` and `argv`, local variables `f` and `f2`, scalar/pointer type DIEs, and declaration DIEs that use `DW_AT_signature`.

## Control Flow
The machine code initializes stack slots for arguments, reads several `argv` entries using `argc` plus offsets, stores those pointers into local structure storage, and returns zero. The debug control path is type-unit-first: full structure definitions are outside the CU, while the CU holds declarations and signature references.

## Dependencies
The file depends on DWARF v4 type-unit support, `.debug_types` COMDAT grouping, `.debug_abbrev`, `.debug_info`, `.debug_str`, and `.debug_line`. It also relies on local labels for function ranges and type-unit boundaries.

## Integration Points
BOLT type handling should keep `main` relocation independent from type-unit preservation. This fixture integrates with DIE reference rewriting, `.debug_types` copying, line-table preservation, and type lookup for local variables during debugger inspection.

## Risks
The type signatures are the contract: if the member layout or names change without recalculating signatures, the fixture becomes misleading. Removing apparently unused type units is unsafe because the CU uses signature declarations. Another risk is merging this fixture with similar DWARF5-style variants without preserving the section-format distinction.

## Test/Build Signals
Expected signals are successful assembly and dwarfdump output showing two `.debug_types` units plus a CU whose local variables reference them. A BOLT regression should assert that `main`, `Foo`, and `Foo2` remain visible and connected after rewrite.

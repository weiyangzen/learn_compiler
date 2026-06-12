# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-duplicate-types-main.s

## Purpose

This fixture is the main-side companion for a DWARF v4 duplicate type-unit test. The source defines `struct Foo` with three `char *` members, creates a local `Foo f` in `main`, and returns zero. Its type unit uses type signature `7448148824980338162`, which the paired helper file manually reuses for a different named type. The purpose is to test duplicate type-signature handling across files.

## Important APIs/Data Structures

The emitted text symbol is `main`. The `.debug_types` COMDAT section has signature `7448148824980338162` and contains a `DW_TAG_type_unit` whose primary `DW_TAG_structure_type` is named `Foo`, byte size 24, with members `c1`, `c2`, and `c3`. The member types point through a pointer type to base type `char`.

The `.debug_info` compile unit describes `main.cpp`, the `main` subprogram, formal parameters `argc` and `argv`, local variable `f`, pointer and base types, and a declaration-only structure DIE with `DW_AT_signature` equal to `7448148824980338162`. This is the canonical side of the signature collision.

## Control Flow

`main` sets up a frame, stores `argc` and `argv`, returns zero in `%eax`, and exits. The runtime code only exists to anchor a compile unit and local variable; the semantic focus is the debug type graph rather than computation.

The debug flow starts from the local variable `f`, resolves through a declaration DIE with `DW_AT_signature`, and expects the consumer to locate the full type definition in `.debug_types`.

## Dependencies

The fixture depends on DWARF v4 type units, `.debug_types` COMDAT grouping, `.debug_info`, `.debug_abbrev`, `.debug_str`, x86-64 CFI, and line tables. It is meant to be used with the helper fixture that deliberately reuses its type-unit signature for another type.

## Integration Points

This file integrates with tests for BOLT or DWARF utilities that parse, deduplicate, rewrite, or index `.debug_types`. It provides the `main` symbol and the expected signature holder for the duplicate-type scenario.

## Risks

If a tool deduplicates by signature without checking the owning object or DIE contents, it may collapse `Foo` and `Foo2a`. If it rewrites type signatures without updating declaration DIEs, the local variable `f` may point to a missing type. There is also risk in preserving COMDAT grouping when multiple type units share or appear to share identities.

## Test/Build Signals

Expected signals include a `.debug_types` unit with signature `7448148824980338162`, strings for `main.cpp`, `main`, `Foo`, `argc`, `argv`, and `f`, and a compile-unit declaration DIE with the same `DW_AT_signature`. Successful combined tests should demonstrate stable behavior when this file is processed with the helper fixture.

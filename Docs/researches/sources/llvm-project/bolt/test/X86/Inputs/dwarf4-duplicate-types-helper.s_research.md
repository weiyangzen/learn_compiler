# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-duplicate-types-helper.s

## Purpose

This fixture provides the helper-side object for a duplicate DWARF v4 type-unit test. The source-level program defines `struct Foo2a` with three `char *` members, creates a local instance in `foo`, and returns zero. The assembly is manually modified so its type unit has the same type signature as the type unit in the paired main fixture, despite representing a differently named structure. The purpose is to test how debug consumers handle duplicate or colliding `.debug_types` signatures across compilation units.

## Important APIs/Data Structures

The emitted code symbol is `_Z3foov`. The `.debug_types` COMDAT section has group signature `1175092228111723119`, but the type-unit header's `Type Signature` field is manually set to `7448148824980338162`, matching the paired main fixture. Its type DIE is a `DW_TAG_structure_type` named `Foo2a`, with byte size 24 and members `c1`, `c2`, and `c3`, each pointing to a `char` pointer type.

The `.debug_info` compile unit describes `helper.cpp`, the `foo` subprogram, a local variable `f`, base type `int`, and a declaration-only structure DIE with `DW_AT_signature` equal to `1175092228111723119`. This means the compile unit references a signature that differs from the manually modified type-unit header signature.

## Control Flow

`_Z3foov` is intentionally trivial: it establishes a frame, returns zero in `%eax`, tears down the frame, and returns. There is no meaningful dataflow for the local `Foo2a f` at runtime; the value exists to force debug type emission and a variable DIE.

The debug control flow is more important than executable control flow. The compile unit points from the variable type to a declaration DIE, then to a type signature. The type unit separately contains the full structure definition and member graph.

## Dependencies

The fixture depends on DWARF v4 `.debug_types` type units, COMDAT group behavior, `.debug_info`, `.debug_abbrev`, `.debug_str`, and x86-64 ELF assembly. It also depends on a paired file with an intentionally matching type-unit signature to make the collision observable.

## Integration Points

This file integrates with duplicate-type tests that link or process helper and main objects together. It exercises type-unit lookup by signature, COMDAT/group decisions, and the treatment of declaration DIEs that reference `DW_AT_signature`.

## Risks

The manual signature mismatch is the core risk. A consumer that keys only on type-unit header signature could merge `Foo2a` with `Foo`, while a consumer that uses only section group identity could see a different signature graph. Either behavior can hide duplicate types or create invalid references. Because the runtime function is trivial, failures are likely to show up only in debug dumps or type-index validation.

## Test/Build Signals

Expected signals include a `.debug_types` section for `Foo2a`, a comment noting the manual signature modification, a compile-unit `DW_AT_signature` of `1175092228111723119`, and string entries for `foo`, `f`, `c1`, `c2`, `c3`, and `Foo2a`. The file should assemble cleanly and preserve the intentionally inconsistent type-signature setup.

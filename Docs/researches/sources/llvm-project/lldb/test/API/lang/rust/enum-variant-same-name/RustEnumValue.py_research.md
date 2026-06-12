# Research: sources/llvm-project/lldb/test/API/lang/rust/enum-variant-same-name/RustEnumValue.py

## Purpose

This helper wraps `lldb.SBValue` objects for Rust enum values and provides a small API for discovering variants, selecting the active variant, and reading the payload. It exists because Rust enum debug info is represented as nested synthetic children with discriminant fields, and the test needs a stable way to navigate that shape.

## Important APIs and Data Structures

The central data structure is `RustEnumValue`, which stores one `lldb.SBValue`. Constants `DISCRIMINANT_MEMBER_NAME = "$discr$"` and `VALUE_MEMBER_NAME = "value"` encode the expected DWARF/LLDB child names. The class uses `SBValue.GetChildAtIndex`, `GetChildMemberWithName`, `GetNumChildren`, `GetDisplayTypeName`, `GetData`, `GetType`, `SBType.GetFieldAtIndex`, and `SBError`. `_getDiscriminantValueAsUnsigned` handles 1-, 2-, 4-, and 8-byte discriminants using typed data reads.

## Control Flow

`_inner()` returns the first child of the wrapped value, which is assumed to hold variant alternatives. `getAllVariantTypes()` loops through all children of that inner value and returns display type names. `getVariantByIndex()` indexes the inner variant and returns its `value` child. `getCurrentVariantIndex()` walks variants, checks for a `$discr$` member, converts it to an unsigned integer, and matches it against `$variant$<value>` naming; if no discriminant exists for a child, that child becomes the default variant. `getCurrentValue()` combines current-index detection with payload lookup.

## Dependencies

The helper depends on LLDB's Python API and the `lldbsuite.test.lldbtest` import environment. It also depends on Rust debug info following LLDB's expected synthetic enum layout: an outer wrapper, an inner variant container, variant children named with discriminant values, optional `$discr$` members, and a `value` child.

## Integration Points

`TestRustEnumVariantSameName.py` imports this helper to inspect a global Rust enum value. The same logic is useful for Rust enum tests where variant names collide across nested enum types, because it compares type names and raw payload data instead of relying on source syntax alone.

## Risks

The helper is tightly coupled to LLDB's current Rust enum presentation. A change in child order, child naming, default-variant representation, or discriminant storage can break it even when the underlying debug info is valid. The byte-size special cases avoid `GetValueAsUnsigned` problems for character-like discriminants, but unusual discriminant sizes or endian assumptions could still be fragile.

## Test and Build Signals

The signal for this file is API test behavior: the imported class must locate `ENUM_INSTANCE`, identify the current `main::A::A` variant, descend into nested `B`, and read the payload byte `10`. Python import success also verifies that the LLDB test runner includes the test directory on `sys.path`.

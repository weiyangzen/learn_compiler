# Research: sources/llvm-project/lldb/include/lldb/Utility/SupportFile.h

## Purpose
Defines `SupportFile`, a small abstraction for source/support files that may either exist on disk or be materialized later from known contents such as debug information.

## Important APIs/Data Structures
`SupportFile` stores an immutable `FileSpec` and optional `Checksum`. The `SupportFileEquality` bitmask controls equality comparisons by file spec, checksum, or checksum-if-both-set. `SupportFileNSP` is a non-null shared pointer alias.

## Control Flow
Callers construct a support file, compare it using `Equal`, query `GetSpecOnly` and `GetChecksum`, and call virtual `Materialize` when a physical file path is needed. The base implementation returns the existing file spec.

## Dependencies
Depends on `Checksum`, `FileSpec`, and `NonNullSharedPtr`.

## Integration Points
This type integrates symbol/source lookup with source materialization logic, especially for breakpoint resolution and debug-info-provided source text.

## Risks
The equality assertion attempts to prevent incompatible checksum modes; callers must choose the correct comparison mode. `Materialize` returns a reference, so derived classes must preserve returned `FileSpec` lifetime.

## Test/Build Signals
Tests should cover each equality mode, absent checksum handling, move-only behavior, and derived materialization. Build signals are limited to include availability and enum bitmask correctness.

# Research: sources/llvm-project/lldb/source/Core/AddressRange.cpp

## Purpose
Implements `AddressRange`, a base `Address` plus byte size, including containment, extension, clearing, validity, dumping, description, and equality.

## Important APIs/Data Structures
Constructors accept raw file address plus `SectionList`, section/offset/size, or existing `Address`. Key methods are `Contains`, `ContainsFileAddress`, `ContainsLoadAddress`, `Extend`, `Clear`, `IsValid`, `Dump`, `DumpDebug`, `GetDescription`, and equality operators.

## Control Flow
Containment first checks module/section compatibility when possible, then compares file or load address offsets against byte size. `Extend` only grows the range when the right-hand range intersects or is adjacent on the right. `Dump` chooses section, file, module, or load formatting and falls back when requested. `GetDescription` prefers load-address ranges and falls back to module/file-address notation.

## Dependencies
Depends on `Address`, `Module`, `Section`, `Target`, `Stream`, `FileSpec`, and LLDB address formatting helpers.

## Integration Points
Used by address resolvers, line entries, symbol ranges, variable scope ranges, and public API wrappers that need half-open address intervals.

## Risks
Range arithmetic assumes valid non-wrapping address plus size. `Extend` is asymmetric and only handles extension to the right. Containment by raw file address can be misleading if callers compare unrelated modules without section context. Zero-sized ranges are invalid.

## Test/Build Signals
Build signal is inclusion in `lldbCore`. Tests should cover same-section and same-module containment, raw address containment, invalid addresses, load-address checks with and without target load mappings, adjacency/intersection extension, dump fallback behavior, and equality on invalid ranges.

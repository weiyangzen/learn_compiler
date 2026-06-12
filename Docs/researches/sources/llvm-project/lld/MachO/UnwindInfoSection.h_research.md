# Research: sources/llvm-project/lld/MachO/UnwindInfoSection.h

## Purpose
Declares the public interface for the Mach-O synthetic unwind-info section.

## Important APIs/Data Structures
`UnwindInfoSection` derives from `SyntheticSection`, tracks a `MapVector` from `(InputSection *, Defined::value)` to `Defined *`, exposes `addSymbol`, `prepare`, and `isNeeded`, and uses `allEntriesAreOmitted` to suppress empty unwind output. `makeUnwindInfoSection()` constructs the implementation.

## Control Flow
Callers add candidate function symbols before relocation scanning finishes. The implementation-specific `prepare` and later `finalize` phases decide which symbols require output and how the final unwind info is written.

## Dependencies
Depends on concat output sections, synthetic section declarations, and LLVM `MapVector`.

## Integration Points
Used by `Writer.cpp` to collect live code symbols and by `SyntheticSections.h` through the `InStruct::unwindInfo` pointer.

## Risks
The deduplication key assumes `(isec, value)` uniquely identifies a final function address before layout. If coalescing or canonicalization changes this contract, unwind entries may be lost or duplicated.

## Test/Build Signals
Header-level build coverage catches interface drift. Mach-O unwind tests indicate whether `isNeeded`, symbol collection, and implementation construction remain correct.

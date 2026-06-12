# Research: sources/llvm-project/libunwind/include/mach-o/compact_unwind_encoding.h

## Purpose
This public Mach-O header defines compact unwind encoding constants and section data structures used by Apple compact unwind metadata.

## Important APIs/Data Structures
It defines `compact_unwind_encoding_t`, architecture-independent flags such as `UNWIND_IS_NOT_FUNCTION_START`, x86/x86_64/ARM64 mode masks and register encodings, `UNWIND_SECTION_VERSION`, top-level unwind info section headers, index entries, second-level page headers, and compressed entry macros.

## Control Flow
There is no runtime control flow; the header describes bit layouts and binary section structures. Runtime code such as `CompactUnwinder.hpp` masks and extracts fields from these encodings to perform virtual unwind steps.

## Dependencies
The header is standalone apart from standard fixed-width integer types and its include guard. It is included by compact unwind runtime code and installed for consumers.

## Integration Points
`CompactUnwinder.hpp` consumes the mode/register/stack masks. Linkers and object producers use the same definitions for `__LD,__compact_unwind` and final `__TEXT,__unwind_info` layouts.

## Risks
Constants must remain binary-compatible with Mach-O tooling and Apple runtime expectations. Any change to mask values, entry layouts, or compressed-entry macros can make unwind info unreadable.

## Test/Build Signals
Build coverage comes from compact unwinder code on Apple/compact-unwind targets. Runtime stack unwinding tests on x86, x86_64, and arm64 Mach-O are the meaningful validation.

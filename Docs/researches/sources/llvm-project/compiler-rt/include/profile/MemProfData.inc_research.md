# Research: sources/llvm-project/compiler-rt/include/profile/MemProfData.inc

## Purpose
This `.inc` file defines the shared raw data format and helper structures for MemProf profiling. It covers magic/version constants, packed metadata structures, memory information block schema expansion, stack-frame identifiers, and raw profile record shapes.

## Important APIs/Data Structures
Key definitions include `MEMPROF_RAW_MAGIC_64`, `MEMPROF_RAW_VERSION`, supported version constants, `MEMPROF_BUILDID_MAX_SIZE`, packed structs, `MemInfoBlock`, and schema expansion from `MIBEntryDef.inc`. The `MemInfoBlock` supports field initialization, clearing/defaulting, and merging newer blocks into accumulated profile state.

## Control Flow
The file uses macro expansion to define fields and related logic from `MIBEntryDef.inc`. Merge behavior updates aggregate metrics and statistics in `MemInfoBlock`, while packed raw structures describe how MemProf data is serialized.

## Dependencies
It depends on standard integer types, packing attributes or MSVC pragmas, and the sibling `MIBEntryDef.inc`. Include sites must provide any surrounding namespace or visibility context expected by LLVM/compiler-rt code.

## Integration Points
Compiler-rt MemProf runtime and LLVM profile tools include this file to agree on raw MemProf records. It is installed when MemProf headers are enabled.

## Risks
Raw version and structure layout changes affect profile compatibility. Packed layout must remain consistent across compilers. Merge semantics are easy to break because different fields represent sums, maxima, minima, timestamps, or flags.

## Test/Build Signals
Signals include successful MemProf runtime/tooling compilation, tests for supported raw versions, and profile round-trip tests that verify `MemInfoBlock` field values after serialization and merge.

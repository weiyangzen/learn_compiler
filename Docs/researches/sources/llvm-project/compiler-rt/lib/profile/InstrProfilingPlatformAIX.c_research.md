# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingPlatformAIX.c

## Purpose
This file supplies AIX/XCOFF-specific profile section handling, binary-id extraction, and keep-alive section references.

## Important APIs/Data Structures
Important functions include `FindBinaryId`, `StrToHex`, `__llvm_write_binary_ids`, `__llvm_profile_register_function`, and `__llvm_profile_register_names_function`. It also defines dummy section entries and `__llvm_profile_keep` references.

## Control Flow
When built on AIX, the binary-id writer locates the XCOFF binary ID, converts hex text into bytes, and writes it through `lprofWriteOneBinaryId`. Registration callbacks are no-ops for normal section discovery, while dummy/keep symbols force linker retention of profiling sections.

## Dependencies
The file is compiled only for `_AIX`. It depends on AIX loader/XCOFF headers, `InstrProfiling.h`, `InstrProfilingInternal.h`, profile section-name macros, and `ProfDataWriter`.

## Integration Points
It supports raw profile binary-id emission and section retention for AIX targets. `InstrProfilingFile.c` consumes binary IDs for `%b` filename expansion and raw profile headers.

## Risks
Binary-id parsing depends on XCOFF loader behavior and fixed prefix handling. Section keep-alive arrays are linker-sensitive. The file is platform-specific and easy to break with cross-platform assumptions.

## Test/Build Signals
AIX builds validate header availability, section names, and XCOFF-specific code. Runtime signals include successful binary-id writing and retained profiling sections in AIX binaries.

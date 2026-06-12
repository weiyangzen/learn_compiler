# Research: sources/llvm-project/compiler-rt/include/profile/InstrProfData.inc

## Purpose
This `.inc` file is the shared schema source for LLVM instrumentation profiling data. It defines profile data fields, value profile layouts, raw profile headers, section names, magic/version constants, and inline helpers used by both compiler-rt runtime code and LLVM tooling.

## Important APIs/Data Structures
The file is macro-driven. Important macro tables include `INSTR_PROF_DATA`, `INSTR_PROF_VTABLE_DATA`, `INSTR_PROF_VALUE_NODE`, `INSTR_PROF_GPU_SECT`, `INSTR_PROF_RAW_HEADER`, `VALUE_PROF_FUNC_PARAM`, `VALUE_PROF_KIND`, `COVMAP_FUNC_RECORD`, `COVMAP_HEADER`, `COVINIT_FUNC`, and `INSTR_PROF_SECT_ENTRY`. Constants include `INSTR_PROF_RAW_MAGIC_64`, `INSTR_PROF_RAW_MAGIC_32`, `INSTR_PROF_RAW_VERSION`, `INSTR_PROF_INDEX_VERSION`, `INSTR_PROF_COVMAP_VERSION`, variant masks, section common names, and alignment/bucket values.

## Control Flow
The file is included multiple times with different macro definitions to generate structs, LLVM IR type descriptions, enums, section tables, and helper declarations. Inline helpers compute value profile sizes, record traversal, bucket mapping, and low-level bit operations such as count-leading-zero and popcount.

## Dependencies
It depends on include-site definitions for macros and types such as `IntPtrT`, `Ctx`, LLVM `Type`, profile runtime declarations, and C/C++ standard integer types. Some sections are guarded for compiler-rt versus LLVM or C++ include contexts.

## Integration Points
Instrumentation runtime code, profile readers/writers, coverage mapping code, and compiler IR generation include this file to keep binary layout and metadata names synchronized. `include/CMakeLists.txt` installs it with profile headers.

## Risks
This file defines serialized ABI and on-disk format details. Changing field order, versions, magic values, section names, or variant masks can break compatibility with existing profraw/profdata files and instrumented binaries. Macro include discipline is critical because wrong macro state changes generated declarations.

## Test/Build Signals
Signals include successful compiler-rt profile runtime builds, LLVM profile tool tests, coverage tests, and compatibility tests that read/write raw and indexed profile data using the declared versions.

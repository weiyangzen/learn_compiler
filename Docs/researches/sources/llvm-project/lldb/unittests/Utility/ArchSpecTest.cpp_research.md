# Research: sources/llvm-project/lldb/unittests/Utility/ArchSpecTest.cpp

## Purpose
Exercises LLDB `ArchSpec` parsing, normalization, merging, compatibility, and truthiness. It captures behavior for Mach-O cpu-subtype triples, LLVM triples, ELF architecture metadata, Apple platform compatibility, and whether vendor/OS/environment components were explicitly specified.

## Important APIs/Data Structures
Key APIs are `ParseMachCPUDashSubtypeTriple`, `ArchSpec::SetTriple`, `SetArchitecture`, `MergeFrom`, `IsExactMatch`, `IsCompatibleMatch`, `GetTriple`, `GetCore`, Mach-O CPU accessors, and component-specified predicates. Data comes from `llvm::Triple`, `llvm::MachO`, `llvm::ELF`, and LLDB core enum values.

## Control Flow
Each GTest case constructs fresh `ArchSpec` objects, applies one parser/merge operation, and checks normalized triple fields and core IDs. Compatibility tests enumerate exact, compatible, and incompatible pairs, then verify `MergeFrom` precedence for macabi and Mach-O unknown cases.

## Dependencies
Depends on `lldb/Utility/ArchSpec.h`, `lldb/lldb-defines.h`, LLVM ELF and MachO binary-format constants, and GTest.

## Integration Points
Protects architecture identification used by object loading, target matching, platform selection, and process/module compatibility decisions.

## Risks
The file documents surprising compatibility semantics with `FIXME` comments: wildcard triples and bare `x86_64` can behave unintuitively, and version information is ignored for compatibility. Changes in LLVM triple normalization can affect explicit-component tests.

## Test/Build Signals
Built into `UtilityTests` through the local CMake file. Failures signal regressions in triple parsing, cpu subtype mapping, Apple-platform compatibility, or merge precedence.

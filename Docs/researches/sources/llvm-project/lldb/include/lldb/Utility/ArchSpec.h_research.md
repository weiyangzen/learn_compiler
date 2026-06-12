# Research: sources/llvm-project/lldb/include/lldb/Utility/ArchSpec.h

## Purpose

`ArchSpec.h` declares LLDB's architecture specification object, centralizing conversions among triples, architecture names, object-file CPU/subtype values, endian settings, ABI flags, and core identifiers.

## Important APIs and Data Structures

- `ArchSpec::Core` enumerates supported CPU cores and wildcard ranges.
- Architecture-specific enums cover MIPS subtypes/ASE/ABI/FP ABI flags, ARM e_flags, RISC-V e_flags/subtypes, and LoongArch e_flags/subtypes.
- Constructors accept LLVM triples, triple strings, architecture names, or object CPU/subtype values.
- Key APIs include `SetTriple()`, `SetArchitecture()`, `MergeFrom()`, `IsMatch()`, `GetArchitectureName()`, `GetClangTargetCPU()`, `GetTargetABI()`, `GetAddressByteSize()`, `GetByteOrder()`, opcode-size queries, `SetFlags()`, and subtarget feature accessors.
- Free helpers include comparison operators and `ParseMachCPUDashSubtypeTriple()`.

## Control Flow

Input triples or CPU/subtype values update `m_triple`, `m_core`, byte order, flags, and subtarget features. Matching compares either exact or compatible architecture identity. Merge fills unspecified vendor/OS/environment fields from another spec to refine generic targets.

## Dependencies

The header depends on LLDB enumerations and forward declarations, `CompletionRequest`, LLVM `Triple`, `StringRef`, and `SubtargetFeatures`.

## Integration Points

`ArchSpec` is used by target creation, object-file parsing, disassemblers, unwind assembly plug-ins, signal tables, ABI selection, expression compilation, and command completion.

## Risks

Architecture aliases and compatibility matching are subtle; widening exact matches can select wrong ABIs or disassemblers. Triple normalization and host defaults affect unspecified fields. Architecture flags contain ABI details not representable in triples.

## Test/Build Signals

Signals include parsing known triples and Mach CPU-subtype forms, matching compatible ARM/MIPS/RISC-V/LoongArch variants, correct endian/address/opcode sizes, completion listing supported architectures, and stable comparison ordering.

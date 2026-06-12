# Research: sources/llvm-project/lldb/source/Target/DynamicRegisterInfo.cpp

## Purpose
Builds runtime register metadata from structured dictionaries or programmatic register descriptors, including register sets, offsets, value-register relationships, invalidation relationships, and generic register numbers.

## Important APIs/data structures
`DynamicRegisterInfo` owns vectors of `RegisterInfo`, `RegisterSet`, set register numbers, set names, value-register maps, invalidation maps, and byte-size metadata. `DynamicRegisterInfo::Register` is the higher-level input form used by programmatic construction. `addSupplementaryRegister` updates parent/child invalidation relationships.

## Control flow
Dictionary parsing validates sets and registers, extracts names, offsets, bit sizes, formats, encodings, register numbers, and invalidate lists. Offsets may be explicit, derived from a bit slice such as `rax[31:0]`, or derived from a composite register list. `Finalize` wires register-set pointers, terminates value/invalidate arrays with `LLDB_INVALID_REGNUM`, expands invalidation dependencies, auto-fills generic registers for common architectures, computes offsets, and marks AArch64 SVE/SME layouts reconfigurable.

## Dependencies
Uses `StructuredData`, `ArchSpec`, `OptionArgParser`, `Args`, `FormatManager`, LLDB logging, LLVM regex/sort utilities, and register-number enums.

## Integration points
Remote process plugins and register contexts use this to describe target registers received from XML/qRegisterInfo or generated locally. ABI helpers can augment missing DWARF/EHFrame/generic mappings.

## Risks
Parsing failures call `Clear` and return zero, often after printing to stdout. Slice/composite registers rely on earlier registers already being available by name. Pointer fields in `RegisterInfo` point into owned vectors, so moves must repair set pointers.

## Test/build signals
Signals include remote register XML/qRegisterInfo tests, pseudo-register invalidation tests, AArch64 SVE reconfiguration tests, and register dump/lookup checks.

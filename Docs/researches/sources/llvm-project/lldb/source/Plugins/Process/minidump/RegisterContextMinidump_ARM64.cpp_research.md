# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/RegisterContextMinidump_ARM64.cpp

## Purpose
Implements a read-only ARM64 minidump register context with GPR, W-register aliases, PC/CPSR, FPSR/FPCR, and V/D/S/H vector register metadata.

## Important APIs/data structures
- `RegisterContextMinidump_ARM64::Context` stores flags, `x[32]`, `pc`, `cpsr`, `fpsr`, `fpcr`, and 32 128-bit vector registers.
- Static register info tables define X/W aliases, generic argument/SP/FP/RA/PC/flags mappings, ARM64 DWARF mappings, and vector subregister views.
- Register sets group general-purpose and floating-point/vector registers.
- Methods implement register count/info/set queries, name lookup, read-only register access, and register-kind conversion.

## Control flow
The constructor reads little-endian context fields from a `DataExtractor` into `m_regs`. Register queries return static entries indexed by internal register numbers. Reads copy the requested byte range from `m_regs` according to `RegisterInfo::byte_offset` and `byte_size`; writes fail.

## Dependencies
Depends on ARM64 DWARF register utilities, LLDB `RegisterValue`, `DataExtractor`, and minidump register-context definitions.

## Integration points
`ThreadMinidump` constructs this context for `aarch64` minidumps. LLDB unwinding and register commands use the generic and DWARF mappings in this file.

## Risks
The implementation exposes many aliasing views over the same vector and GPR storage; byte offsets must remain exact. Context flags are declared but not used for selective validity, so missing groups may look present. Endianness is fixed little-endian.

## Test/build signals
Built by the minidump plugin. Tests should check all ARM64 register counts/sets, generic mappings, X/W alias reads, PC/SP/FP/LR reads, vector subregister views, and write rejection.

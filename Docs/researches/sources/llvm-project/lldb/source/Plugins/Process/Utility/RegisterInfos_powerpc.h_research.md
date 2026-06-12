# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_powerpc.h

## Purpose
This header defines shared 32-bit and 64-bit PowerPC `RegisterInfo` tables for LLDB process utilities. It is designed for textual inclusion with `DECLARE_REGISTER_INFOS_POWERPC_STRUCT` so the same `POWERPC_REGS` macro can produce multiple ABI variants.

## Important APIs/data structures
The key generated arrays are `g_register_infos_powerpc64`, `g_register_infos_powerpc32`, and `g_register_infos_powerpc64_32`. The `POWERPC_REGS` macro expands GPR, FPR, and VMX register descriptors. `GPR_OFFSET`, `FPR_OFFSET`, `VMX_OFFSET`, and `GPR_SIZE` compute storage offsets and sizes against including-side `GPR32`, `GPR64`, `FPR`, and `VMX` structs.

## Control flow
There is no runtime execution path. The preprocessor first defines register-entry helpers, expands the shared register list under different `GPR` type aliases, then undefines helper macros. The `powerpc64_32` variant adjusts 64-bit GPR offsets to expose 32-bit values from the high or low portion selected by the offset expression.

## Dependencies
The header depends on LLDB register metadata types/constants, PowerPC DWARF constants named `dwarf_*_powerpc`, LLDB enum constants such as `gpr_*_powerpc`, and storage structs supplied by the includer. It includes `<cstddef>` but otherwise relies on prior context.

## Integration points
Process register contexts include the correct generated array for the target ABI. Generic register mappings identify stack pointer `r1`, arguments `r3`-`r10`, link register `lr`, condition register `cr`, and `pc`.

## Risks
The macro style is sensitive to includer setup. A mismatch between `GPR32`/`GPR64` layout and kernel/user register data will produce wrong offsets. The `powerpc64_32` offset override is subtle and should be reviewed carefully for endian and ABI assumptions.

## Test/build signals
`static_assert`s verify that the 32-bit and 64-bit arrays have `k_num_registers_powerpc` entries and that the 64/32 table has the same byte size as the 64-bit table. Runtime signals include PowerPC register dump correctness, stack unwinding, breakpoint resume behavior, and VMX register access.

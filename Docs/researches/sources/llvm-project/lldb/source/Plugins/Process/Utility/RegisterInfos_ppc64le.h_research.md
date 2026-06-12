# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_ppc64le.h

## Purpose
This header generates the little-endian PPC64LE register metadata table for LLDB. It mirrors the PPC64 register-bank model but uses PPC64LE-specific enum and DWARF namespaces, plus a Linux-style GPR layout that includes `origr3`, `softe`, and `trap`.

## Important APIs/data structures
The important output is `static lldb_private::RegisterInfo g_register_infos_ppc64le[]`. It defines local `GPR`, `FPR`, `VMX`, and `VSX` storage structs, then uses macro helpers for GPR, FPR, VMX, and VSX entries. The register list covers 64-bit GPRs, `fpscr`, 32 VMX registers plus `vscr` and `vrsave`, and 64 VSX registers.

## Control flow
The file has no runtime branches. Under `DECLARE_REGISTER_INFOS_PPC64LE_STRUCT`, it expands `POWERPC_REGS`, builds the static table, then verifies the entry count against `k_num_registers_ppc64le`.

## Dependencies
It depends on `Utility/PPC64LE_DWARF_Registers.h`, `lldb-ppc64le-register-enums.h`, LLDB `RegisterInfo`, and constants such as `LLDB_REGNUM_GENERIC_PC`. The local struct definitions are part of the include contract and define the byte layout used by offset macros.

## Integration points
PPC64LE register contexts use this table to map kernel-style register blobs into LLDB's register interface. Generic mappings identify `r1` as SP, `r3`-`r10` as arguments, `pc`, `lr`, and `cr`.

## Risks
The VSX list contains a suspicious duplicate `DEFINE_VSX(vs50, ...)` where `vs60` would be expected. If intentional, enum/table count may still pass but register naming and offsets could be wrong. The table's Linux-flavored GPR layout must match the source of register data.

## Test/build signals
The `static_assert` catches total count mismatch. Targeted validation should read all PPC64LE GPR/FPR/VMX/VSX names, especially `vs59`-`vs63`, and confirm PC/LR/CR behavior in unwinding and breakpoint tests.

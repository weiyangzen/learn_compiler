# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_mips.h

## Purpose
This header emits MIPS `RegisterInfo` metadata when included with `DECLARE_REGISTER_INFOS_MIPS_STRUCT`. It maps Linux MIPS user-area GPR, FPR, and MSA vector layouts into LLDB register descriptions.

## Important APIs/data structures
Offset macros compute positions for GPR, FPR, and MSA fields inside `UserArea`. Macros define GPR entries, floating-point entries, FPR control entries, MSA vector entries, and MSA control entries. `dwarf_opcode_mips` is attached to FPR entries as a DWARF expression byte sequence. The emitted `g_register_infos_mips` table includes scalar registers, FPRs, FCSR/FIR/config5, MSA w0-w31, MCSR/MIR, and duplicated FPU control fields in the MSA block.

## Control flow
All behavior is macro expansion under `DECLARE_REGISTER_INFOS_MIPS_STRUCT`; consumers get a static table. The header undefines helper macros after table emission.

## Dependencies
It includes `lldb/Core/dwarf.h` and LLVM compiler helpers. It depends on MIPS register enums and layout structs from `RegisterContext_mips.h`, plus LLDB register enum constants from the including context.

## Integration points
MIPS process utility code includes this header to materialize `RegisterInfo` entries for register reads, writes, register display, DWARF register lookup, and MSA vector support.

## Risks
`DEFINE_GPR` uses half the size of each 64-bit GPR field, reflecting 32-bit MIPS register width; this is easy to misinterpret. One MSA entry for `w20` uses `dwarf_w10_mips` as its first kind, which is suspicious and should be covered by tests. The DWARF opcode byte sequence attached to FPRs is specialized and must remain consistent with register semantics.

## Test/build signals
The static assertion checks the table size against `k_num_registers_mips`. Runtime tests should validate GPR sizes, FPR DWARF expressions, MSA register numbering, and the suspected `w20` DWARF mapping.

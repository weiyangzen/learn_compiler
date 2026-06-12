# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_loongarch64.h

## Purpose
This header emits the LoongArch64 `RegisterInfo` table under `DECLARE_REGISTER_INFOS_LOONGARCH64_STRUCT`. It maps LoongArch GPR, FPR, FCC/FCSR, LSX, and LASX registers to LLDB metadata.

## Important APIs/data structures
The header requires `GPR_OFFSET`, `FPR_OFFSET`, `LSX_OFFSET`, and `LASX_OFFSET`, and also uses `FCC_OFFSET`/`FCSR_OFFSET` supplied by the including file. Macros define kind arrays and entries for 64-bit GPRs, 64-bit FPRs, 1-byte FCC fields, 4-byte FCSR, 128-bit LSX vectors, and 256-bit LASX vectors. The emitted `g_register_infos_loongarch64` table includes alternate ABI names such as `ra`, `sp`, `a0`, `fp`, and floating aliases.

## Control flow
All work happens through include-time macro expansion. The resulting table is static data consumed by `RegisterInfoPOSIX_loongarch64`.

## Dependencies
It includes LLDB define/enumeration/private headers, `Utility/LoongArch_DWARF_Registers.h`, and `lldb-loongarch-register-enums.h`. It uses `loongarch_dwarf` constants and assumes EHFrame and DWARF numbers match.

## Integration points
`RegisterInfoPOSIX_loongarch64.cpp` materializes this table and uses its enum ranges for set membership. Unwind and expression evaluation rely on the `kinds` arrays populated from LoongArch DWARF constants.

## Risks
The table assumes static availability of LSX and LASX registers. If hardware feature gating is introduced, register-set count and table construction will need to change. Offsets are entirely macro-supplied, so bad including macros produce silently wrong metadata.

## Test/build signals
Build catches missing register enum names and offset macros. Runtime tests should validate ABI alternate names, generic roles for ra/sp/a0-a7/fp/pc, and vector register sizes for LSX and LASX.

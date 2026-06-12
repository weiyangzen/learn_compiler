# Research: sources/linux/arch/xtensa/variants/test_kc705_be/include/variant/tie-asm.h

## Purpose
This generated assembler header defines the complete extra-state save/restore contract for `test_kc705_be`. It covers both ordinary optional Xtensa state and the `AudioEngineLX` coprocessor state used by the HiFi2-enabled variant.

## Important APIs/Data Structures
- `xchal_ncp_store` / `xchal_ncp_load` handle `THREADPTR`, `ACCLO`, `ACCHI`, `BR`, `SCOMPARE1`, and `M0`-`M3`.
- `xchal_cp_AudioEngineLX_store` and `xchal_cp_AudioEngineLX_load` alias `xchal_cp1_store` / `xchal_cp1_load`.
- The CP1 macros save and restore six AudioEngine user registers (`AE_OVF_SAR`, `AE_BITHEAD`, `AE_TS_FTS_BU_BP`, `AE_SD_NO`, `AE_CBEGIN0`, `AE_CEND0`) plus `aep0`-`aep7` and `aeq0`-`aeq3`.
- `XCHAL_CP1_NUM_ATMPS` and `XCHAL_SA_NUM_ATMPS` are `1`; the CP1 save area requires 8-byte alignment.
- Empty `xchal_cpN_store/load` macros are emitted for unconfigured coprocessors.

## Control Flow
The NCP path follows the newer Cadence pattern: global compiler-used state first, then compiler-used caller-saved state, then non-default caller-saved state. The CP1 path is linear and carefully staged: save user registers, stream `aep` registers, bump the pointer, then save `aeq` registers. The load path mirrors that order with different pointer adjustments.

## Dependencies
The macros depend on generic Xtensa save-area helpers plus assembler support for AudioEngine instructions such as `ae_sp24x2s.i`, `ae_sq56s.i`, `ae_lp24x2.i`, and `ae_lq56.i`. They must remain consistent with the CP1 save-area metadata in [`tie.h`](./tie.h_research.md).

## Integration Points
This file is the critical bridge between the HiFi2-enabled core description in [`core.h`](./core.h_research.md) and any scheduler, exception, or signal path that must preserve DSP state. It is also where the abstract AudioEngine coprocessor becomes concrete register traffic.

## Risks
The CP1 block is alignment-sensitive and uses non-obvious offset bookkeeping through `.Lxchal_pofs_` and `.Lxchal_ofs_`. If consumers allocate the wrong size or omit CP1 handling while `CPENABLE` is active, DSP corruption will be silent and severe.

## Test/Build Signals
Build-time signals include successful assembly with AudioEngineLX mnemonics enabled. Runtime validation should exercise context switching or trap entry while AudioEngine registers are live to confirm the 120-byte CP1 save area is handled correctly.

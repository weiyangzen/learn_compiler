# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_sh_mask.h

## Purpose

This header defines VCE 4.0 register field shifts and masks. It is the bitfield companion to `vce_4_0_offset.h`, enabling AMDGPU code to program VCE 4.0 encoder registers, UENC clock controls, LMI/cache controls, MMSCH virtual-function state, and hardware-version/status fields.

## Important APIs/Data Structures

- Header guard: `_vce_4_0_SH_MASK_HEADER`.
- The exported API is the generated `VCE_*__FIELD__SHIFT` and `VCE_*__FIELD_MASK` macro table.
- Address-block groupings are `vce0_vce_dec`, `vce0_ctl_dec`, `vce0_vce_sclk_dec`, `vce0_mmsch_dec`, and `vce0_vce_rb_pg_dec`.
- VCE status and hardware-version fields expose job busy, VCPU report, UENC busy, VCE configuration, instance ID, and version data.
- VCPU control includes clock enable, ED enable, RBBM reset, and one-cache-surface enable. Cache offset/size fields cover regions 0 through 8.
- Soft reset is expanded across many sub-blocks, including ECPU, UENC, FME, MIF, DBF, ENT, TBE, LCM, CTL, IME, IH, SEM, DCAP, ACAP, TAP, LMI, LMI_UMC, AVMUX, VREG, DCAP_FSM, and VEP.
- Ring-buffer fields cover primary, secondary, and third rings, plus RB arbitration and CGTT override.
- Clock-gating fields are detailed for `VCE_CLOCK_GATING_A/B`, `VCE_UENC_CLOCK_GATING`, `VCE_UENC_REG_CLOCK_GATING`, and `VCE_UENC_CLOCK_GATING_2`.
- Interrupt fields include trap interrupt and semaphore wait-fail timeout bits.
- LMI fields include UMC urgent/stall bits, coherency bits, VCPU cache flush/enable, CID swap/transaction/urgent fields, and 64-bit/40-bit VCPU cache BARs.
- MMSCH VF fields cover VMIDs, context/GPCOM buffer addresses and sizes, and mailbox host/response data.

## Control Flow

There is no direct control flow. The macros support consumer control sequences for reset/clock gating, cache-region setup, LMI configuration, ring-buffer initialization, interrupt handling, scheduler mailbox setup, and status/version decoding.

## Dependencies

This file has no includes. It depends on matching register offsets from `vce_4_0_offset.h`, reset values from `vce_4_0_default.h`, and AMDGPU register helpers that perform mask/shift operations. It is version-specific and should not be mixed with VCE 1.0 through 3.0 offsets.

## Integration Points

The header integrates with VCE 4.0 hardware bring-up, encode submission, power/clock management, memory coherency and swap setup, virtualization/scheduler mailbox state, interrupt handling, and hardware-version discovery. The MMSCH fields are a notable integration surface beyond the older VCE ring/cache-only maps.

## Risks

- The field surface is much larger than older VCE generations; shared code can accidentally omit VCE 4.0-only reset, cache, interrupt, or MMSCH fields.
- Many reset and clock-force bits have destructive or power-impacting behavior if written with stale values.
- 64-bit cache BAR fields use 8-bit masks while 40-bit BAR fields use 32-bit masks; confusing the two BAR families can truncate addresses.
- Semaphore timeout and trap interrupt bits share interrupt registers, requiring precise read/modify/write behavior.
- Field macros do not validate values before shifting; out-of-range values can be truncated into hardware registers.

## Test/Build Signals

Build validation is successful compilation of VCE 4.0 paths using these macros. Runtime signals include correct hardware-version decoding, VCPU cache setup across the expected regions, stable ring-buffer operation, expected clock-gating and reset behavior, LMI/cache coherency operation, MMSCH mailbox response, semaphore/trap interrupt delivery, and successful encode workloads.

# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_3_0_sh_mask.h

## Purpose

This header defines VCE 3.0 field masks and shifts for AMDGPU register programming. It complements `vce_3_0_d.h` by describing how to encode and decode fields inside the VCE 3.0 registers.

## Important APIs/Data Structures

- Header guard: `VCE_3_0_SH_MASK_H`.
- The exported API is the generated `VCE_*__FIELD_MASK` and `VCE_*__FIELD__SHIFT` macro set.
- `VCE_STATUS` includes job busy, VCPU report, UENC busy, VCE configuration, and VCE instance ID fields.
- VCPU control and cache region fields mirror earlier generations for clock/reset and cache offsets/sizes.
- Ring-buffer macros include primary, secondary, and third ring-buffer base, size, read pointer, and write pointer fields.
- `VCE_RB_ARB_CTRL__VCE_CGTT_OVERRIDE` exposes a clock-gating override field not present in the VCE 2.0 shift/mask file.
- Trap interrupt fields are defined for enable, status, and acknowledgement registers.
- LMI fields include 40-bit cache BAR, UMC stall, coherency enable, swap controls, and swap-control 2/3 fields.

## Control Flow

There is no executable control flow. These constants support consumer-side register programming flows: configure VCPU/cache, establish one or more rings, set clock-gating overrides, enable/ack interrupts, and interpret status bits while firmware and encode jobs run.

## Dependencies

The header has no direct includes. It depends on matching register offsets from `vce_3_0_d.h`, AMDGPU register access helpers, and VCE 3.0 hardware semantics. Code shared with VCE 2.0 must handle VCE 3.0-only third-ring and status identity fields explicitly.

## Integration Points

The macros integrate with VCE 3.0 encode scheduling across multiple rings, hardware instance/configuration discovery, clock-gating control, LMI/cache setup, and interrupt handling. The instance/configuration fields provide hooks for multi-instance or harvested hardware handling in generation-aware code.

## Risks

- Third-ring fields have the same shape as primary/secondary ring fields but must be paired with the third-ring address constants.
- Status identity bits can be misread if consumers use older masks that only cover busy/report fields.
- Clock-gating override writes can affect power behavior and debugging if they are not restored.
- The mask macros permit invalid input truncation if consumers shift values without range checking.

## Test/Build Signals

Build signals include successful compilation of VCE 3.0 generation paths. Runtime signals include correct VCE status decoding, working primary/secondary/third ring submission where supported, interrupt trap handling, expected clock-gating behavior, and successful encode workloads.

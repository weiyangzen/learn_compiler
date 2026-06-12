# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_5_0_sh_mask.h

## Purpose

`uvd_5_0_sh_mask.h` is a generated-style AMD UVD 5.0 register field header. It does not implement behavior; it publishes bit masks and bit shifts for UVD 5.0 registers so driver code can compose, update, and decode hardware register values without embedding raw field positions at each call site.

The file contains 1,019 preprocessor definitions: 509 `*_MASK` macros, 509 matching `*__SHIFT` macros, and the include guard. The covered registers include semaphore control, GP command dispatch to the video CPU, decoder address configuration, local-memory-interface BAR and VMID fields, clock-gating control/status, soft reset, ring-buffer control, interrupt/status, power-gating FSM, memory-interface tiling, and JPEG address configuration.

## Important APIs/Data Structures

The public interface is entirely preprocessor constants:

- `REGISTER__FIELD_MASK` identifies the field bits inside a 32-bit register value.
- `REGISTER__FIELD__SHIFT` identifies the low-bit shift used to encode or decode that field.
- Register groups with broad field coverage include `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_UDEC_STATUS`, `UVD_CGC_MEM_CTRL`, `UVD_SOFT_RESET`, `UVD_VCPU_CNTL`, `UVD_LMI_CTRL`, `UVD_LMI_CTRL2`, `UVD_LMI_STATUS`, `UVD_LMI_SWAP_CNTL`, `UVD_MP_SWAP_CNTL`, `UVD_UDEC_ADDR_CONFIG`, `UVD_UDEC_DB_ADDR_CONFIG`, `UVD_UDEC_DBW_ADDR_CONFIG`, `UVD_PGFSM_CONFIG`, and the `UVD_MIF_*_ADDR_CONFIG` registers.

The header relies on naming consistency with address headers such as `uvd_5_0_d.h` or equivalent generated register-address definitions. A typical consumer writes a register through a separate `mmUVD_*` address macro and uses these `UVD_*__*` constants to construct the payload.

## Control Flow

There is no runtime control flow in this file. The only compile-time flow is the include guard `UVD_5_0_SH_MASK_H`.

The implied hardware-programming flow is:

1. Include this field header with the matching UVD 5.0 register-address header.
2. Read or initialize a 32-bit register value.
3. Clear a field with `value &= ~FIELD_MASK`.
4. Insert a field with `(encoded << FIELD__SHIFT) & FIELD_MASK`.
5. Write the value to the matching `mmUVD_*` register through the AMDGPU register access layer.

## Dependencies

This header has no C includes and declares no functions or objects. Its real dependency is on the AMD UVD 5.0 register model: mask/shift values must match the hardware block and the address macros used by the including driver.

The file also depends on consumers treating values as fixed-width register bit patterns. Most fields fit within 32-bit registers, while 64-bit base addresses are represented by paired low/high registers such as `UVD_LMI_RBC_RB_64BIT_BAR_LOW` and `UVD_LMI_RBC_RB_64BIT_BAR_HIGH`.

## Integration Points

The constants integrate with AMDGPU UVD setup paths that program:

- semaphore request addresses and command fields through `UVD_SEMA_*`;
- firmware or host commands through `UVD_GPCOM_VCPU_*`;
- decoder and JPEG memory tiling through `UVD_UDEC_*`, `UVD_MIF_*`, and `UVD_JPEG_ADDR_CONFIG`;
- ring buffers and indirect buffers through `UVD_LMI_RBC_*`, `UVD_RBC_*`, and `UVD_RB_*`-related payload fields;
- power, clock gating, and reset sequences through `UVD_CGC_*`, `UVD_PGFSM_*`, `UVD_POWER_STATUS`, `UVD_SOFT_RESET`, and `UVD_VCPU_CNTL`.

Because it is an architecture-versioned header, it should be included only by UVD 5.0 paths or by compatibility code that explicitly knows the UVD 5.0 layout.

## Risks

The main risk is silent hardware misprogramming. A wrong mask, shift, or version pairing can compile cleanly while setting the wrong field in a register. That can break firmware boot, ring-buffer progress, address translation, clock gating, reset sequencing, or video decode stability.

Another risk is confusing UVD generations. This UVD 5.0 header is very similar to the UVD 6.0 field header, but small differences matter. For example, UVD 6.0 adds `UVD_POWER_STATUS_U` field definitions that are not present here. Reusing this file in a UVD 6.0 path would omit generation-specific fields.

Since the file is likely generated from hardware register descriptions, hand edits are risky unless validated against the source register specification.

## Test/Build Signals

Build coverage comes from compiling drivers that include the UVD 5.0 ASIC register headers. Useful signals include compiler failures for missing or duplicate macro names, warnings from malformed macro expressions, and successful AMDGPU builds for configurations that enable older UVD support.

Runtime validation requires hardware or emulator coverage. Strong signals are successful UVD firmware initialization, stable ring-buffer pointer movement, correct semaphore and VMID behavior, clean suspend/resume or power-gating transitions, and video decode workloads completing without GPU hangs or register timeout messages.

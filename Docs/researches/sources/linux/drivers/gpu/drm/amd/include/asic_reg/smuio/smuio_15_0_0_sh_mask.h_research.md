# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_0_sh_mask.h

## Purpose

This generated header defines bit shifts and masks for SMUIO 15.0.0 registers in the AMDGPU register-description set. It complements `smuio_15_0_0_offset.h` by describing how to decode or compose fields inside the registers addressed by that offset header.

The file covers miscellaneous package/scratch/pinstrap fields, reset/GFX miscellaneous control fields, TSC/timekeeping fields, and software display timer fields.

## Important APIs/Data Structures

The public API is a set of macros following `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important groups include:

- `SMUIO_MCM_CONFIG` fields: `DIE_ID`, `PKG_TYPE`, `SOCKET_ID`, `CONSOLE_K`, `CONSOLE_A`, and `PKG_SUBTYPE`.
- Full-width misc registers: `IP_DISCOVERY_VERSION` and `SCRATCH_REGISTER0` through `SCRATCH_REGISTER7`.
- `IO_SMUIO_PINSTRAP` fields for audio port connection and audio strap state.
- `SMUIO_GFX_MISC_CNTL` fields for `SMU_GFX_cold_vs_gfxoff` and `PWR_GFXOFF_STATUS`.
- TSC fields for power-good reference-clock gap cycles, golden TSC increment/count upper/lower halves, SOC golden TSC shadow halves, and SOC gap power-good state.
- Software timer fields for virtual reset requests, display timer interrupt count/control bits, debug status, elapsed-time compare controls, global pulse width/enabling, and interrupt-handler credit/trigger/clock-gate controls.

No C data objects or executable routines are declared.

## Control Flow

There is no runtime control flow. Macro order mirrors the hardware block order: misc, reset, TSC, and software timer.

External users perform the actual control flow: read a register by offset, apply the appropriate mask and shift, update or test fields, then optionally write a modified value. Timer and interrupt fields imply sequencing in the consumer code, such as enabling a timer interrupt, observing debug/status bits, acknowledging status, or configuring elapsed-time comparison.

## Dependencies

The header is self-contained apart from the include guard `_smuio_15_0_0_SH_MASK_HEADER`. It depends conceptually on the matching 15.0.0 offset header for register addresses and on AMDGPU register access helpers for MMIO reads/writes.

## Integration Points

This file integrates with SMUIO 15.0.0 driver code that decodes package topology, reads scratch and discovery registers, checks IO pinstrap audio state, queries GFXOFF status, handles TSC-related values, services virtual reset requests, and programs display timer interrupts.

The elapsed-control macros `PWR_DISP_TIMER_ELAPSED_CONTROL__*` and `PWR_DISP_TIMER2_ELAPSED_CONTROL__*` align with the extra elapsed-control offsets in `smuio_15_0_0_offset.h`. They are a version-specific integration point that should not be assumed present in all SMUIO 15.x variants.

## Risks

- `SMUIO_MCM_CONFIG` differs from the 14.0.2 layout: `PKG_TYPE`, `SOCKET_ID`, and `PKG_SUBTYPE` masks/shifts are not identical, making cross-version reuse dangerous.
- `SMUIO_GFX_MISC_CNTL__PWR_GFXOFF_STATUS_MASK` covers bits `1:2` while the shift is `0x1`; callers must treat it as a multi-bit field, not a boolean.
- Many field names are hardware-generated and encode register semantics only partially; write-one-to-clear, read-only, reserved, and side-effect behavior is not visible in this header.
- Timer interrupt mask naming includes both the register-level word `MASK` and the field suffix, producing macros such as `PWR_DISP_TIMER_CONTROL__DISP_TIMER_INT_MASK_MASK`; this is easy to mistype in consumer code.

## Test/Build Signals

Successful kernel or module compilation is the first signal that consumer code references valid macro names. Functional signals require SMUIO 15.0.0 hardware or register simulation: correct package decode, expected pinstrap values, GFXOFF status changes, stable TSC reads, virtual reset request handling, and display timer interrupt programming/acknowledgement.

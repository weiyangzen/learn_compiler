# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_3_sh_mask.h

## Purpose
`smuio_13_0_3_sh_mask.h` defines bit shifts and masks for fields in SMUIO 13.0.3 registers. It complements `smuio_13_0_3_offset.h` by describing how to interpret or compose the 32-bit register values reached through the offset macros.

## Important APIs/data structures
- Header guard: `_smuio_13_0_3_SH_MASK_HEADER`.
- Reset fields: `SMUIO_MP_RESET_INTR` and watchdog force controls in `SMUIO_SOC_HALT`.
- TSC/power-good fields: pre/post PWROK refclk gap counts, 56-bit-style golden TSC increment/count split across upper and lower registers, SOC shadow registers, and `SOC_GAP_PWROK`.
- Software timer fields: `PWR_VIRT_RESET_REQ` has VF FLR and PF FLR bits; display timer 1 and 2 have count, enable/disable, mask, acknowledge, type, mode, running/status/debug fields; `PWR_IH_CONTROL` exposes interrupt-handler credit and trigger masks.
- Misc fields: `SMUIO_MCM_CONFIG` exposes die ID, package type, socket ID, package subtype, console flags, and topology ID; `IP_DISCOVERY_VERSION` and scratch registers are full-width fields.
- GPIO fields: GPIO pad mask/output/enable/input/receiver/pull control, pinstrap bits 0 through 30, DFT pinstraps, interrupt status/enable/type/polarity/ack fields, PCC GPIO select, SMIO controls, open-drain selection, and four MP interrupt status registers.

## Control flow
The header has no branches or functions. Runtime users read a register at the offset from the companion offset header, apply the `_MASK`, then shift by `__SHIFT` to recover a logical value. For writes, callers shift a logical value into position and mask it before updating the register. Common flows include reading `SMUIO_MCM_CONFIG` for topology, configuring display timers and acknowledging their interrupts, and programming GPIO interrupt polarity/type before enabling or acknowledging events.

## Dependencies
The file depends on the SMUIO 13.0.3 hardware field layout and on callers using the matching 13.0.3 offset header. It has no include dependencies of its own beyond the C preprocessor. Its field names and masks are part of the low-level ABI expected by SMUIO 13.0.3 driver code.

## Integration points
This header integrates with AMDGPU SMUIO 13.0.3 code paths that need topology identity, timer interrupt control, reset or halt controls, scratch registers, and GPIO/SMIO behavior. It is also the field-level contract for code that interprets the offsets defined in `smuio_13_0_3_offset.h`.

## Risks
- The `SMUIO_MCM_CONFIG` layout differs from other SMUIO revisions; package, socket, and topology extraction must use this revision's shifts and masks.
- Interrupt acknowledge fields are write-sensitive; using status masks where acknowledge masks are expected can leave interrupts pending or clear the wrong source.
- Several wide fields use masks such as `0xFFFFFFFFL`, `0x80000000L`, and `0xFFFFFF80L`; callers should avoid signed arithmetic surprises.
- GPIO masks do not uniformly cover all 32 bits: many GPIO data fields use `0x7FFFFFFF`, interrupt fields use `0x1FFFFFFF`, and software-initiated interrupt controls use bit 31.
- This file does not define register offsets, so inclusion without the companion offset header is insufficient for register access.

## Test/build signals
Build signals are successful compilation of SMUIO 13.0.3 users that reference the field macros. Static validation should ensure register names match the 13.0.3 offset header and that every non-comment-only field is used with an appropriate mask/shift pair. Runtime signals include correct package identity decoding, working display-timer interrupts, accurate GPIO pinstrap and interrupt behavior, and no unexpected reset/halt side effects.

# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_0_offset.h

## Purpose

This generated header defines SMUIO 15.0.0 register offsets and base-index selectors for AMDGPU register access. It provides register identity and addressing metadata only; field layout is supplied by the companion `smuio_15_0_0_sh_mask.h` header.

The file maps four SMUIO address blocks: miscellaneous state, reset/GFX miscellaneous control, TSC/timekeeping, and software display timers.

## Important APIs/Data Structures

The public API is a list of preprocessor macros using two patterns:

- `regNAME` gives the register offset used by AMDGPU register access helpers.
- `regNAME_BASE_IDX` gives the base index used to select the correct MMIO base aperture for that register.

Important register groups are:

- Misc block at base address `0x5a000`: `regSMUIO_MCM_CONFIG`, `regIP_DISCOVERY_VERSION`, `regSCRATCH_REGISTER0` through `regSCRATCH_REGISTER7`, and `regIO_SMUIO_PINSTRAP`.
- Reset block at base address `0x5a300`: `regSMUIO_GFX_MISC_CNTL`.
- TSC block at base address `0x5a8a0`: `regPWROK_REFCLK_GAP_CYCLES`, golden TSC increment/count upper/lower registers, SOC golden TSC shadow upper/lower registers, and `regSOC_GAP_PWROK`.
- Software timer block at base address `0x5aca8`: `regPWR_VIRT_RESET_REQ`, display timer control/debug/elapsed-control pairs for timer 1 and timer 2, `regPWR_DISP_TIMER_GLOBAL_CONTROL`, and `regPWR_IH_CONTROL`.

There are no functions, structs, enums, or executable statements.

## Control Flow

There is no runtime control flow. The declaration order follows hardware address blocks, and each register is immediately followed by its `_BASE_IDX` macro.

Consumer flow is external: code chooses a `reg*` macro, combines it with the associated base index through AMDGPU register read/write helpers, and uses matching shift/mask macros to manipulate fields in the loaded or stored 32-bit value.

## Dependencies

This header is self-contained apart from its include guard `_smuio_15_0_0_OFFSET_HEADER`. It depends conceptually on the AMDGPU register-access framework understanding base indices `0` and `1`, and on the matching SMUIO 15.0.0 shift/mask header for bitfield interpretation.

## Integration Points

The direct integration point is SMUIO 15.0.0 AMDGPU code that reads package configuration, scratch registers, pinstrap state, GFX power/off status, TSC values, display timer state, or interrupt-helper control. The offset macros are expected to be included by version-specific SMUIO implementation code and combined with register-field macros from `smuio_15_0_0_sh_mask.h`.

The register set is narrower than the 15.0.8 offset header in this work item: it does not include I2C, ROM, GPIO, or SMIO offset blocks. Code that needs those blocks must use a version that exposes them.

## Risks

- Offset values and base indices are hardware-version-specific; using 15.0.0 offsets on a different SMUIO version can read or write unrelated registers.
- `regIP_DISCOVERY_VERSION` and scratch registers use base index `1` while `regSMUIO_MCM_CONFIG` uses base index `0` in the same nominal misc block, so callers must preserve the per-register base index rather than infer one base for the whole group.
- Timer elapsed-control registers exist here and in the 15.0.0 mask header but are absent from the 15.0.8 offset list in this work item, so shared code must handle version differences.
- This header does not encode access permissions, volatility, side effects, or reserved-bit behavior.

## Test/Build Signals

Compile-time validation is limited to successful inclusion and successful resolution of `reg*` and `_BASE_IDX` macro names referenced by SMUIO 15.0.0 code. Runtime signals include correct discovery/version reads, stable scratch-register access, correct package/socket decode when paired with the matching mask header, proper GFX miscellaneous status reads, and working software display timer interrupt behavior on SMUIO 15.0.0 hardware.

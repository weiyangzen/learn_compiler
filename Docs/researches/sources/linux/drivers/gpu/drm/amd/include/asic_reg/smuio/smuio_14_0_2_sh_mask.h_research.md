# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_14_0_2_sh_mask.h

## Purpose

This generated header defines bit shifts and masks for SMUIO 14.0.2 registers in the AMDGPU Linux driver register-description set. It does not contain executable logic; it is a compile-time contract for decoding and composing MMIO register values after a companion offset header identifies the register address.

The file covers several SMUIO address blocks: TSC/timekeeping, software display timers, miscellaneous package/scratch state, two CKSVII2C controller instances, ROM access, GPIO pad control, GPIO interrupts, and SMIO selection/control fields.

## Important APIs/Data Structures

The public surface is a large set of preprocessor macros using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Important groups include:

- TSC fields for `PWROK_REFCLK_GAP_CYCLES`, `GOLDEN_TSC_INCREMENT_*`, `GOLDEN_TSC_COUNT_*`, `SOC_GOLDEN_TSC_SHADOW_*`, and `SOC_GAP_PWROK`.
- Software timer fields for `PWR_VIRT_RESET_REQ`, `PWR_DISP_TIMER_CONTROL`, `PWR_DISP_TIMER_DEBUG`, `PWR_DISP_TIMER2_CONTROL`, `PWR_DISP_TIMER2_DEBUG`, `PWR_DISP_TIMER_GLOBAL_CONTROL`, and `PWR_IH_CONTROL`.
- Miscellaneous fields for `SMUIO_MCM_CONFIG`, `IP_DISCOVERY_VERSION`, and `SCRATCH_REGISTER0` through `SCRATCH_REGISTER7`.
- I2C controller fields for `CKSVII2C_IC_*` and mirrored `CKSVII2C1_IC_*` registers, including control, target address, data command, SCL timing counters, interrupt status/mask bits, enable/status bits, SDA setup/hold, spike length, and component identity.
- ROM fields for `ROM_CNTL`, `PAGE_MIRROR_CNTL`, `ROM_STATUS`, `CGTT_ROM_CLK_CTRL0`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`, `ROM_SW_*`, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.
- GPIO/SMIO fields for `SMU_GPIOPAD_*`, `SMUIO_GPIO_INT*_SELECT`, `SMU_GPIOPAD_MP_INT*_STAT`, `SMIO_INDEX`, `S0_VID_SMIO_CNTL`, `S1_VID_SMIO_CNTL`, `OPEN_DRAIN_SELECT`, and `SMIO_ENABLE`.

There are no C structs, enums, functions, or storage declarations.

## Control Flow

There is no runtime control flow. The only ordering is declarative: fields are grouped by `addressBlock` comments, then by register comments, and each register exposes shift constants before mask constants.

Consumer code typically follows this pattern: read or construct a 32-bit register value, isolate a field with `FIELD_MASK`, and shift it by `FIELD__SHIFT`; for writes, shift a field value into position and mask it before combining with the target register value.

## Dependencies

This header is self-contained apart from C preprocessor support and its include guard `_smuio_14_0_2_SH_MASK_HEADER`. It is meaningful only when paired with matching SMUIO 14.0.2 register offset definitions and AMDGPU register access helpers. The comments indicate generated hardware address blocks but no external headers are included here.

## Integration Points

The macros integrate with AMDGPU SMUIO implementation files and version-specific SMUIO headers that need 14.0.2 bitfield layouts. Likely integration points are register accessor macros that accept `reg*` offsets from a matching offset header and these `*_SHIFT`/`*_MASK` values for field manipulation.

The I2C, ROM, and GPIO sections are broad enough to support low-level SMUIO sideband features beyond simple timekeeping. The duplicate `CKSVII2C` and `CKSVII2C1` field families allow code to target either controller instance while using the same register semantics with instance-specific macro names.

## Risks

- Because this is generated hardware metadata, any typo in a mask or shift can silently corrupt MMIO programming and is hard to catch with normal unit tests.
- Several registers have comments but no masks for every named hardware concept, especially clear/status registers in the I2C block; consumers must not assume a full field description exists for every register.
- Version drift is significant: 14.0.2 includes I2C, ROM, and GPIO/SMIO fields that are absent from the smaller 15.0.0 shift/mask header in this work item.
- `SMUIO_MCM_CONFIG` field placement differs from 15.0.0, so sharing field macros across SMUIO versions would decode package/socket information incorrectly.
- Some masks intentionally cover almost the full register, such as `0xFFFFFFFFL`, `0x7FFFFFFFL`, and `0x1FFFFFFFL`; callers must preserve reserved bits when hardware requires read-modify-write behavior.

## Test/Build Signals

The main build signal is successful compilation of AMDGPU code that includes this header and uses its macros. Since the file contains only macro definitions, compile failures would mainly reveal missing or renamed macro references, duplicate macro definitions in an include path, or malformed constants.

Runtime validation depends on hardware or register-level tests: correct TSC values, display timer interrupts, virtual reset requests, I2C status/interrupt handling, ROM access sequencing, and GPIO interrupt behavior are the meaningful signals that the masks match the silicon specification.

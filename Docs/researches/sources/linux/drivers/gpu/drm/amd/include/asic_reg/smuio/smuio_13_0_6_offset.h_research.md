# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_6_offset.h

## Purpose
`smuio_13_0_6_offset.h` defines the SMUIO 13.0.6 register offset map. It provides symbolic offsets and base-index selectors for reset, TSC, software timer, misc, dual I2C, ROM, and GPIO address blocks.

## Important APIs/data structures
- Header guard: `_smuio_13_0_6_OFFSET_HEADER`.
- Reset block at base address `0x5a300`: `regSMUIO_MP_RESET_INTR` and `regSMUIO_SOC_HALT`, both with base index `0`.
- TSC block at base address `0x5a8a0`: PWROK gap, golden TSC increment/count, SOC shadow, and `SOC_GAP_PWROK`, all with base index `1`.
- Software timer block at base address `0x5ac70`: display-timer control/debug pairs, global control, and `PWR_IH_CONTROL`, all with base index `1`; unlike 13.0.3, this listed file has no `regPWR_VIRT_RESET_REQ`.
- Misc block at base address `0x5a000`: `SMUIO_MCM_CONFIG` at base index `0`, IP discovery and scratch registers at base index `1`.
- I2C block at base address `0x5a100`: two parallel controller register sets, `CKSVII2C_*` at offsets `0x0040` through `0x006f` and `CKSVII2C1_*` at offsets `0x0080` through `0x00af`, plus `regSMUIO_PWRMGT`.
- ROM block at base address `0x5a380`: ROM control/status/index/data/start/software command registers and `regROM_SW_DATA_1` through `regROM_SW_DATA_64`.
- GPIO block at base address `0x5a500`: GPIO pad control, pinstraps, interrupt routing/status/acknowledge, SMIO controls, open-drain selection, and MP interrupt status registers.

## Control flow
The file has no runtime control flow. Driver code selects a `reg...` macro and its corresponding `..._BASE_IDX`, reads or writes through the SOC register-access layer, and applies masks from a compatible shift/mask header. The offset ordering reflects hardware programming areas: reset and timing first, then misc state, I2C engines, ROM access registers, and GPIO/SMIO control.

## Dependencies
This header is preprocessor-only and depends on the SMUIO 13.0.6 hardware address map. Correct use depends on the SOC15 register-access machinery understanding the base index values. Field extraction or composition requires a matching SMUIO 13.0.6 shift/mask description, while code that only needs raw offsets, such as ROM index/data accessors, may use these symbols directly.

## Integration points
The ROM symbols are direct integration points for BIOS/ROM access code that needs `regROM_INDEX` and `regROM_DATA`. The I2C symbols support low-level SMU I2C programming for two controllers. The reset, TSC, software timer, misc, and GPIO offsets support topology reads, timing/power-good state, display-timer interrupts, scratch registers, and pin/interrupt control on SMUIO 13.0.6 ASICs.

## Risks
- Base indices differ from SMUIO 13.0.3 for similar register names; cross-version code must not assume shared base-index values.
- The large ROM software-data window is repetitive and easy to index incorrectly in manual code.
- Dual I2C controller blocks are structurally similar but offset by `0x40`; using the wrong controller prefix can silently target the wrong bus.
- Missing `regPWR_VIRT_RESET_REQ` relative to the 13.0.3 listed offset file is a version difference that callers must handle.
- Offset headers provide no field-level protection; writes to ROM command, I2C enable, reset, or interrupt registers require correct masks from the companion field definitions.

## Test/build signals
Build signals are resolution of all expected 13.0.6 `reg...` and `..._BASE_IDX` references. Static validation should confirm that code pairs each offset with the same-named base index and does not mix 13.0.3 base indices with this file. Runtime signals include successful ROM index/data access, working I2C controller transactions, plausible SMUIO identity and scratch-register reads, expected display-timer interrupt behavior, and correct GPIO interrupt routing on SMUIO 13.0.6 hardware.

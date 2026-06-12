# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_0_0_sh_mask.h

## Purpose

This header supplies AMDGPU DPCS/DCIO 4.0.0 register field definitions. For each supported register field it provides a compile-time shift macro and a mask macro so driver code can construct, update, and decode register values without hard-coded bit positions.

The file is generated, declarative hardware metadata. It has an SPDX/license header, an include guard, address-block comments, register comments, and `#define` constants only; it contains no runtime code or mutable data.

## Important APIs/Data Structures

The public API is the macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

- Include guard: `_dpcs_4_0_0_SH_MASK_HEADER`.
- Core DCIO/DPCS fields cover generic mux selection, DCIO test-clock selection and clock gate disable, genlock clock output selection, UNIPHY A-E channel inversion, UNIPHY A-E channel crossbar source selection, per-channel DOUT enables, UNIPHY write-command delay, pinstrap status, intercept state, pattern generation, BL PWM frame-start display selection, genlock/swaplock pad selection and mask controls, debug/test index/data registers, debug output routing, debug enable, and soft reset bits for UNIPHY, power sequencers, and DLPC.
- GPIO/DDC fields cover DDC1-DDC5 and DDCVGA clock/data masks, pull-down enable, receive state, AUX pad mode and polarity, hardware power-down permission, data/address/output-enable/output-value bits, and DDCVGA-specific input polarity and drive strength.
- AUX and pad-control fields cover panel/backlight power-sequencer GPIO timing selection, pad strength, AUX pad wake and receive selection, AUX comparator selection, I2C bias/resistance selections, AUX termination, DP/DN swap, hysteresis tuning, AUX control nibbles, VOD tuning, DDC pad I2C mode/control, 1.2 V I2C enable bits, and AUX/I2C PHY power-good status.

## Control Flow

There is no runtime control flow in this file. The C preprocessor exposes the macros once the include guard admits the header. Runtime flow belongs to consumers that read a register, mask off a field, shift a new value into place, and write the result back, or that decode a read value by applying a mask and shifting down.

The organization follows the same two address blocks as the matching offset header:

1. `dpcssys_dcio_dcio_dispdec` fields describe the core DCIO/DPCS control, link, clock, debug, synchronization, pattern, and reset registers.
2. `dpcssys_dcio_dcio_chip_dispdec` fields describe DDC/AUX GPIO pads, power-sequencer GPIOs, AUX analog tuning, and AUX/I2C pad power status.

## Dependencies

This header is self-contained and has no `#include` directives. It depends on convention and correct pairing with other generated AMDGPU register headers:

- Consumers need `dpcs_4_0_0_offset.h` to obtain the register offsets corresponding to these field names.
- Register write helpers or local macros must apply the `_MASK` and `__SHIFT` values correctly and preserve unrelated bits in read-modify-write sequences.
- ASIC selection code must ensure these DPCS/DCIO 4.0.0 field definitions are used only with compatible hardware.
- The field names, widths, and bit positions must stay synchronized with AMD's generated register database and with any default-value headers for the same block.

## Integration Points

- Display-link initialization uses the UNIPHY inversion, crossbar, DOUT-enable, write-delay, and soft-reset fields while preparing physical lanes.
- Clock and debug paths use DCIO test-clock, reference-clock, debug-index/data, debug-output, and debug-enable masks for validation and diagnostics.
- Synchronized-display features use genlock, swaplock, and BL PWM frame-start fields to route readiness and timing signals.
- Connector and sideband communication paths use the DDC/AUX GPIO mask, enable, output, receive, polarity, pad-mode, wake, receive-select, and power-good fields.
- Panel/backlight and board-control paths use power-sequencer GPIO selection and pad strength fields.
- Board tuning and signal-integrity paths use AUX comparator, termination, DP/DN swap, hysteresis, control, VOD, I2C bias, I2C mode, and voltage-enable fields.

## Risks

- Incorrect shifts or masks can silently write the wrong bits, causing broken link training, dead AUX/DDC communication, bad hotplug behavior, reset sequencing issues, or display synchronization failures.
- Several masks use high bits such as `0x80000000L` or full-width `0xFFFFFFFFL`; callers should avoid signedness assumptions and use the same integer-width conventions as the surrounding AMDGPU code.
- Field width is only implied by the mask. Callers must still validate that values fit before shifting them into a register field.
- Repeated families such as UNIPHY A-E, DDC1-DDC5, AUX1-AUX6, and power sequencer 0/1 can hide one-off generation errors that are not visible until a specific connector or lane is exercised.
- This header does not provide offsets or reset defaults by itself, so using it with the wrong DPCS version or offset header would produce plausible-looking but incorrect register operations.

## Test/Build Signals

- AMDGPU/DC objects that include the DPCS/DCIO 4.0.0 register headers should compile with all referenced field macros resolved.
- Static consistency checks should confirm each field has the expected `__SHIFT` and `_MASK` pair and that repeated register families preserve intentional field placement.
- Hardware smoke tests on a compatible ASIC should show successful display initialization, connector detection, DDC/I2C reads, DisplayPort AUX transactions, hotplug handling, link training, and panel/backlight sequencing.
- Debug, pattern-generator, test-clock, genlock, and swaplock exercises provide additional runtime signals for fields outside the common connector path.
- There are no direct unit tests for this generated header alone; useful confidence comes from generated-header validation, kernel build coverage, and hardware bring-up or regression tests that touch the DPCS/DCIO block.

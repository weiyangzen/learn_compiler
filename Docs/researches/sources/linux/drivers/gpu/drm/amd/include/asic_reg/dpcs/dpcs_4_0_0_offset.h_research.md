# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_0_0_offset.h

## Purpose

This header is the AMDGPU register offset map for the DPCS/DCIO 4.0.0 display connectivity block. It gives C preprocessor names to memory-mapped register offsets so ASIC-specific display code can address DCIO, UNIPHY, DDC, AUX, GPIO, power-sequencer, genlock, swaplock, and debug registers without embedding raw numeric offsets.

The file is declarative generated register data. It contains the SPDX/license header, an include guard, address-block comments, and `#define` constants only; it has no C functions, runtime state, or executable logic.

## Important APIs/Data Structures

The public API is the set of `reg...` offset macros plus matching `reg..._BASE_IDX` macros.

- Include guard: `_dpcs_4_0_0_OFFSET_HEADER`.
- `dpcssys_dcio_dcio_dispdec` defines the core DCIO/DPCS register offsets, including generic selection registers, DCIO/ref-clock control, UNIPHY A-E link and channel crossbar control, write-command delay, pinstrap status, spare/debug/test registers, pattern generator controls, BL PWM frame-start selection, genlock and swaplock pad controls, test-clock source selection, debug output control, debug configuration, and soft reset.
- `dpcssys_dcio_dcio_chip_dispdec` defines chip-level display I/O offsets for DDC1-DDC5 and DDCVGA GPIO mask/data/enable/output registers, power-sequencer GPIO enable registers, GPIO pad strength, PHY AUX control, AUX pad control/tuning registers, and AUX/I2C pad power-good status.
- Every listed register has a matching `_BASE_IDX` macro with value `2`, indicating this register block is accessed through AMDGPU's base-indexed register access conventions for this ASIC layout.

## Control Flow

There is no runtime control flow. At compile time, the include guard either exposes or suppresses the macro definitions. Runtime behavior is entirely in consumers that pass these offsets and base indices to AMDGPU register read/write helpers.

The logical order of the file still reflects hardware grouping:

1. Core DCIO/DPCS display decoder offsets cover clocking, UNIPHY link wiring, pattern/debug/test controls, genlock/swaplock, and reset.
2. Chip-level DCIO display decoder offsets cover external display I/O pads: DDC/AUX GPIOs, VGA-style DDC, panel power sequencing, pad strength, AUX analog controls, and pad power status.

## Dependencies

This header has no `#include` directives and does not depend directly on C types or kernel helper macros. Its practical dependencies are external:

- AMDGPU display/DC code must provide the register access helpers that combine `reg...` offsets with `_BASE_IDX` values and the correct MMIO aperture.
- The companion `dpcs_4_0_0_sh_mask.h` header is needed to interpret or update individual fields inside the registers named here.
- ASIC selection code must include this header only for hardware compatible with the DPCS/DCIO 4.0.0 register map.
- The numeric offsets are hardware-contract data, likely generated from AMD register descriptions; the source register database is the authority for these values.

## Integration Points

This header integrates with low-level AMD display initialization and service code that configures physical display links and their sideband pins.

- UNIPHY link and channel crossbar offsets are used by display-link bring-up paths that map logical display streams to physical lanes and optionally invert channels.
- DCIO clock, reference-clock, write-delay, pattern-generator, test-clock, debug, and soft-reset offsets support initialization, diagnostics, link validation, and block reset sequencing.
- Genlock and swaplock pad offsets integrate with synchronized display workflows that coordinate flip readiness and external sync signals.
- DDC/AUX GPIO offsets integrate with connector detection, I2C/DDC communication, DisplayPort AUX transactions, hotplug-related pad control, and board-specific pin routing.
- Power-sequencer GPIO and BL PWM frame-start offsets integrate with panel/backlight control paths.
- Pad strength, AUX tuning, and AUX/I2C power-good offsets integrate with board bring-up, signal integrity tuning, and low-level health checks.

## Risks

- A wrong offset can make a register access target unrelated hardware, which may break display link training, AUX/DDC communication, panel power sequencing, debug output, or reset behavior.
- All `_BASE_IDX` values are `2`; shared code must not assume that other ASIC generations or register blocks use the same base index.
- Repeated register families such as UNIPHY A-E and DDC1-DDC5 are easy places for off-by-one or copy/paste mistakes in generated data or consumers that derive adjacent offsets.
- The offset header does not encode bit semantics. Consumers must pair it with the correct DPCS 4.0.0 mask/shift header before modifying fields.
- Manual edits are risky because this file represents generated hardware register-contract data and should remain synchronized with AMD's register database.

## Test/Build Signals

- AMDGPU/DC build coverage should compile any code including this header with all expected `reg...` and `reg..._BASE_IDX` macros resolved.
- Preprocessor-level consistency checks can verify that every offset macro used by DPCS/DCIO 4.0.0 code has a matching base-index macro.
- Hardware boot or display smoke tests on a matching ASIC should initialize display links without MMIO faults and should keep DDC/AUX, hotplug, and panel power sequencing functional.
- Link training, connector enumeration, DisplayPort AUX/I2C transactions, genlock/swaplock scenarios, and debug/test-clock paths are the runtime signals most likely to expose bad offset data.
- There are no direct unit tests for this header alone; validation is indirect through driver build coverage, generated-header checks, and ASIC bring-up tests.

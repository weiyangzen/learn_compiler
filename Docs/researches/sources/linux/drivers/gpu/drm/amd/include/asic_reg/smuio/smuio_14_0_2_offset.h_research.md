# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_14_0_2_offset.h

## Purpose

This generated AMDGPU SMUIO 14.0.2 register header maps SMUIO register names to numeric offsets and base-index identifiers. It covers TSC, software timer, miscellaneous, I2C, ROM, and GPIO address blocks. The file contains no executable logic; it is a compile-time register-address contract for ASIC-specific driver code.

Offsets in this file identify where each register lives. Companion shift/mask headers provide the bit layout inside those registers.

## Important APIs/Data Structures

- Header guard: `_smuio_14_0_2_OFFSET_HEADER`.
- The public API surface is a set of `reg<REGISTER>` offset macros and matching `reg<REGISTER>_BASE_IDX` macros.
- TSC block `smuio_smuio_tsc_SmuSmuioDec` has base address comment `0x5a8a0` and defines offsets for `PWROK_REFCLK_GAP_CYCLES`, golden TSC increment/count upper and lower registers, SOC golden TSC shadow registers, and `SOC_GAP_PWROK`. These entries use base index `1`.
- Software timer block `smuio_smuio_swtimer_SmuSmuioDec` has base address comment `0x5aca8` and defines `PWR_VIRT_RESET_REQ`, display timer control/debug pairs, display timer global control, and `PWR_IH_CONTROL`. These entries use base index `1`.
- Miscellaneous block `smuio_smuio_misc_SmuSmuioDec` has base address comment `0x5a000` and defines `SMUIO_MCM_CONFIG`, `IP_DISCOVERY_VERSION`, and scratch registers `SCRATCH_REGISTER0` through `SCRATCH_REGISTER7`. `SMUIO_MCM_CONFIG` uses base index `0`; most other misc entries use base index `1`.
- I2C block `smuio_smuio_i2c_SmuSmuioDec` has base address comment `0x5a100` and defines two I2C controller register windows: `CKSVII2C_*` at offsets `0x0040` through `0x006f`, and `CKSVII2C1_*` at offsets `0x0080` through `0x00af`. It also defines `SMUIO_PWRMGT` at `0x018c`. These entries use base index `0`.
- ROM block `smuio_smuio_rom_SmuSmuioDec` has base address comment `0x5a380` and defines ROM control/status/index/data/start, software control/status/command, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`. These entries use base index `0`.
- GPIO block `smuio_smuio_gpio_SmuSmuioDec` has base address comment `0x5a500` and defines GPIO pad control/status, pin strap, interrupt, PCC select, S0/S1, SMIO, open-drain, and MP interrupt status registers. These entries use base index `0`.

## Control Flow

There is no runtime control flow in this header. Driver control flow is external:

1. ASIC selection code includes the SMUIO 14.0.2 generated register headers.
2. A consumer chooses a `reg...` macro for the target register and passes its offset and `_BASE_IDX` value into the AMDGPU register-access layer.
3. The register value is interpreted or composed with companion shift/mask macros for the same hardware generation.

The order of definitions is organized by hardware address block rather than by a software call graph.

## Dependencies

- This header has no direct includes and no type dependencies.
- Consumers depend on AMDGPU register access helpers to interpret base index `0` versus `1` correctly.
- Correct behavior depends on pairing these offsets with matching SMUIO 14.0.2 field definitions and on including this header only for hardware that implements the same register map.
- The base address comments document hardware address blocks but are not used by the preprocessor; the active interface is the offset and base-index macros.

## Integration Points

- TSC offsets integrate with timing and power sequencing code that reads or programs golden TSC values and power-ok gap state.
- Software timer offsets integrate with display timer interrupt programming, virtual reset requests, timer debug reads, and power interrupt-handler control.
- Miscellaneous offsets integrate with MCM/package identification, IP discovery version checks, and scratch-register firmware/driver handoff.
- I2C offsets integrate with SMUIO I2C controller configuration, timing, interrupt handling, FIFO level/threshold reads, DMA threshold programming, component capability discovery, and clock-gating through `SMUIO_PWRMGT`.
- ROM offsets integrate with indexed ROM access, SPI/ROM control, software ROM command/status exchange, and the 64-word software data window.
- GPIO offsets integrate with pad configuration, strap reads, GPIO interrupt status/acknowledge/enable/type/polarity handling, interrupt routing, SMIO control, and open-drain configuration.

## Risks

- Offsets are ASIC-specific. Using SMUIO 14.0.2 offsets on another SMUIO revision can silently target incorrect hardware registers.
- Base indices are mixed: some blocks use index `0`, while TSC and software timer use index `1`, and the misc block contains both. Callers that ignore `_BASE_IDX` can address the wrong register aperture.
- The I2C block contains two parallel controller windows separated by `0x40`. Code that assumes only one controller or derives controller 1 offsets without checking the generated definitions can miss gaps such as the jump from `CLR_RESTART_DET` to component registers.
- ROM software data registers are a long contiguous range, but control/status registers around them are not all contiguous. Bulk access code must use the named offsets or a verified range.
- This header defines addresses only. It does not describe side effects such as interrupt clear-on-read, write-one-to-clear acknowledgements, FIFO state changes, or ROM command sequencing.

## Test/Build Signals

- Build signal: SMUIO 14.0.2 AMDGPU code should compile without undefined `reg...` or `reg..._BASE_IDX` macros for the listed registers.
- Header hygiene signal: duplicate inclusion should be harmless because of `_smuio_14_0_2_OFFSET_HEADER`.
- Register-map signal: runtime access on matching hardware should validate representative reads from each base-index group, especially TSC/software timer entries with base index `1` and I2C/ROM/GPIO entries with base index `0`.
- Regression signal: likely failures show up as bad IP discovery or scratch values, display timer interrupt failures, I2C transfer timeouts, ROM read failures, wrong GPIO strap/interrupt behavior, or virtual reset request misrouting.

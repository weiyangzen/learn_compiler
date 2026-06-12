# Research: sources/linux/arch/mips/include/asm/mach-au1x00/au1xxx_psc.h

## Purpose
This header defines the register-level programming model for the Alchemy Programmable Serial Controllers. It covers protocol selection and control plus detailed register layouts and bit fields for AC97, I2S, SPI, and SMBus operating modes.

## Important APIs/Data Structures
Important data structures are the protocol register overlays `psc_i2s_t` and `psc_spi_t`. The rest of the API is macro-based: common PSC selection/control fields, per-mode register offsets, FIFO thresholds, word-length/divider builders, mask/status/event bits, and protocol-control flags across AC97/I2S/SPI/SMBus modes.

## Control Flow
A PSC driver first selects the operating mode with `PSC_SEL_*` and enables the block through `PSC_CTRL_*`. It then programs the mode-specific config, unmasks relevant events, and starts RX/TX protocol state through the corresponding PCR bits. Runtime operation revolves around polling or interrupting on the status/event bitmaps while pushing data through the shared TX/RX register.

## Dependencies
The header uses fixed-width integer types and is meant to be paired with MMIO access and PSC driver logic elsewhere in the tree. It also depends on `au1000.h` for PSC base addresses when used in a full platform context.

## Integration Points
It is the register contract for multiple upper-layer drivers: AC97 audio, I2S audio, SPI master/slave logic, and SMBus/I2C-like controllers. Platform data headers such as `au1550_spi.h` complement this file by supplying board-specific policy on top of these raw registers.

## Risks
One hardware block serves multiple protocols, so mode selection and register interpretation must stay aligned. Reusing the same PSC instance with the wrong field set would produce protocol-level breakage that may look like device faults rather than a PSC configuration bug.

## Test/Build Signals
Compile-time validation is mostly type/macro availability. Runtime confidence comes from correct protocol selection, expected FIFO and event behavior, stable serial timings, and working interrupt-driven data flow in each supported PSC mode.

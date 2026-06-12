# Research: sources/linux/include/linux/smc91x.h

## Purpose
This header defines platform data and option flags for the SMSC/SMC91x Ethernet controller driver, describing bus access widths, I/O shift, DMA availability, wait behavior, LED modes, and a PXA-specific alignment workaround.

## Important APIs/Data Structures
The key data structure is `struct smc91x_platdata` with `flags`, `leda`, `ledb`, and `pxa_u16_align4`. Important flags are `SMC91X_USE_8BIT`, `SMC91X_USE_16BIT`, `SMC91X_USE_32BIT`, `SMC91X_NOWAIT`, `SMC91X_IO_SHIFT_*`, `SMC91X_IO_SHIFT(x)`, and `SMC91X_USE_DMA`. LED constants include `RPC_LED_100_10`, reserved, 10M, full-duplex, TX/RX, 100M, TX, and RX modes.

## Control Flow
There is no executable logic beyond the `SMC91X_IO_SHIFT()` extraction macro. Platform setup fills `smc91x_platdata`, and the driver uses the flags to select valid register access widths, address shifting, optional DMA, wait behavior, LED programming, and the PXA unaligned 16-bit write workaround.

## Dependencies
The header only relies on `bool` being available to consumers. It assumes platform code and the SMC91x driver agree on the meaning of flags and LED constants.

## Integration Points
Board files, device tree translation code, or platform-device setup provide this platform data to the SMC91x Ethernet driver. The driver uses it during probe and hardware setup before registering the network device.

## Risks
Declaring only 32-bit access is explicitly invalid because the driver requires 8-bit or 16-bit support. Wrong I/O shift or access-width flags can corrupt register addressing, and incorrect LED modes or DMA flags can misconfigure board-specific wiring.

## Test/Build Signals
Build the SMC91x driver and any platform users. Runtime signals include successful probe, correct register access on the target bus width, functional packet transmit/receive, LED behavior matching board wiring, and no alignment faults on affected PXA systems.

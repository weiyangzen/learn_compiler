# Research: sources/linux/drivers/mtd/nand/raw/txx9ndfmc.c

## Purpose

`txx9ndfmc.c` implements the Toshiba TXx9 SoC NAND flash memory controller. It is a platform-data driven legacy NAND controller that can expose up to four NAND channels and provides simple hardware Hamming ECC assistance.

## Important APIs/Data Structures

- `struct txx9ndfmc_drvdata` stores the mapped register base, per-channel MTD pointers, calculated hold/strobe timing fields, and a shared NAND controller.
- `struct txx9ndfmc_priv` stores one channel's platform device pointer, embedded `nand_chip`, chip-select index, and allocated MTD name.
- Register helpers `ndregaddr()`, `txx9ndfmc_read()`, and `txx9ndfmc_write()` apply the platform-data register shift.
- Legacy callbacks implement byte reads, buffer reads/writes, command/control, and ready/busy.
- `txx9ndfmc_attach_chip()` configures on-host ECC as 1-bit Hamming over 256-byte or 512-byte data, using the controller to calculate ECC bytes and software Hamming correction to correct them.

## Control Flow

Probe reads platform data, maps registers, converts hold and strobe pulse width from nanoseconds to bus-clock cycles, initializes the shared controller, resets and programs the hardware, and then iterates channel bits from `plat->ch_mask`.

For each enabled channel, probe allocates a private object, sets legacy NAND callbacks, assigns the shared controller, sets chip-select and MTD name, applies 16-bit bus flags from `wide_mask`, scans one chip, registers MTD, and stores the MTD pointer in driver data.

Command control updates CLE/ALE/CE bits in `NDFMCR`, optionally programs the TX4939 CS field, writes command bytes through `NDFDTR`, and performs a dummy write for platforms that require latch updates. Buffer writes temporarily set the write-enable bit and write one byte per 32-bit data register access.

Remove unregisters every successfully registered MTD, cleans each chip, and frees per-channel names/private objects. Resume reinitializes controller timing and mode registers.

## Dependencies

- Platform data from `linux/platform_data/txx9/ndfmc.h`, including clock rate, timing overrides, channel masks, width masks, flags, and register shift.
- Raw NAND legacy callbacks and MTD registration.
- Optional PM resume support through platform-driver resume hook.

## Integration Points

- The driver has no OF table; board/platform code must instantiate `txx9ndfmc` with platform data.
- Multiple channels share one controller object and register window, with channel selection encoded into `NDFMCR`.
- MTD names are generated from the platform device name, with `.N` suffixes when more than one channel is enabled.

## Risks

- Probe continues when individual channel allocation or scan fails and still returns success, so a partially populated controller is possible.
- `mtd_device_register()` return value is not checked in the per-channel loop before storing the MTD pointer.
- Hardware ECC calculation byte order is controller-specific and correction is layered over `rawnand_sw_hamming_correct`.
- Timing values are clamped to 4-bit fields; invalid platform clocks or flags can silently produce marginal timings.
- Register access uses raw reads/writes and platform-data shifts, so incorrect platform data can address the wrong registers.

## Test/Build Signals

- Build requires raw NAND/MTD and TXx9 NDFMC platform data definitions.
- Tests should cover single and multi-channel probe, 8-bit and 16-bit chips, platform flags (`NO_RSTR`, `USE_BSPRT`, `DUMMYWRITE`, `HOLDADD`), hardware ECC calculation/correction, erase/read/write/status commands, and resume reinitialization.
- Runtime signals include the timing info log, reset failure log, allocation errors, scan failures, and MTD unregister warnings on remove.

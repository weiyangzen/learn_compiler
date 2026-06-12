# Research: sources/linux/drivers/misc/lattice-ecp3-config.c

## Purpose

This file implements an SPI driver that loads a `lattice-ecp3.bit` firmware bitstream into supported Lattice ECP3 FPGAs. It detects the FPGA JTAG ID over SPI, clears configuration memory, streams a WRITE_INC command plus firmware data, and checks the DONE bit.

## Important APIs/Data Structures

- `struct fpga_data` contains a completion used to synchronize async firmware loading with driver removal.
- `struct ecp3_dev ecp3_dev[]` lists supported reversed JTAG IDs for ECP3-17 and ECP3-35 devices.
- `firmware_load()` is the asynchronous firmware callback and performs all SPI command sequencing.
- `lattice_ecp3_probe()` requests firmware with `request_firmware_nowait()`.
- `lattice_ecp3_remove()` waits for firmware loading/configuration to finish.
- `lattice_ecp3_driver` binds SPI IDs `"ecp3-17"` and `"ecp3-35"`.

## Control Flow

- Probe allocates state, initializes the completion, and starts asynchronous firmware loading with uevent fallback.
- The firmware callback validates firmware presence and size, reads the FPGA ID, checks it against supported devices, reads status, allocates a transfer buffer, and prepends the WRITE_INC command frame.
- It sends REFRESH, WRITE_EN, and CLEAR commands, then polls READ_STATUS until the cleared status value appears or a 5 second timeout expires.
- It streams the firmware buffer, sends WRITE_DIS, reads final status, logs whether DONE is set, releases firmware, frees memory, and completes the wait object.
- Remove waits on `fw_loaded` so driver data is not freed while the async callback is still running.

## Dependencies

- Linux firmware loader, SPI core, completions, sleeps, unaligned big-endian helpers, and module firmware declarations.
- Requires a firmware file named `lattice-ecp3.bit`.
- Assumes the target FPGA supports the documented ECP3 slave SPI command set.

## Integration Points

- Userspace firmware infrastructure supplies the bitstream.
- Board/SPI registration creates a compatible SPI device ID.
- Kernel logs report detected FPGA type, configuration progress, timeout, and DONE status.

## Risks

- Several SPI operations in the callback ignore return values, so bus errors can be reported only indirectly through later status checks.
- `release_firmware()` is only called on the successful path after buffer allocation; early firmware validation and unsupported-ID exits do not release a non-null firmware object in this snapshot.
- The code expects exact `FPGA_STATUS_CLEARED`, which may be too strict if harmless status bits are set.
- Async firmware loading means remove/probe races must continue to respect the completion.

## Test/Build Signals

- Build signal: SPI and firmware loader APIs compile, and `MODULE_FIRMWARE("lattice-ecp3.bit")` advertises the dependency.
- Probe signal: driver logs registration immediately and later logs detected FPGA identity.
- Runtime signal: final status has `FPGA_STATUS_DONE` set after bitstream transfer.
- Failure signal: unsupported JEDEC ID, zero-size firmware, allocation failure, or clear timeout logs an explicit error.

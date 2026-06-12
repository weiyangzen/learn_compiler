# Research: sources/linux/drivers/misc/gehc-achc.c

## Purpose

This file implements an SPI driver for the GE Healthcare ACHC device and its NXP Kinetis EzPort programming interface. It exposes sysfs controls to reset the device and trigger firmware flashing from `achc.bin`.

## Important APIs/Data Structures

- `struct achc_data` stores the main SPI device, ancillary EzPort SPI device, reset GPIO, and a mutex protecting device access.
- EzPort command constants cover write enable, status read, fast read, reset, bulk erase, sector erase, and section program.
- `ezport_start_programming()` and `ezport_stop_programming()` enter and leave EzPort programming mode using chip-select and reset sequencing.
- Flash helpers include status read, write-enable polling, bulk/sector erase, program transfer, read/compare, firmware flashing, and firmware verification.
- Sysfs attributes are write-only `update_firmware` and read/write `reset`.

## Control Flow

- Probe configures the main SPI device for 300 kHz, 8-bit words, mode 0, allocates `achc_data`, and initializes the device mutex.
- Probe reads a second `reg` entry from device tree, creates an ancillary SPI device for the EzPort chip-select, registers cleanup for it, and acquires the reset GPIO.
- Writing `1` to `update_firmware` locks the device, enters EzPort programming mode, requests firmware file `achc.bin`, flashes it, verifies it when possible, exits programming mode, and returns the byte count on success.
- Firmware flashing checks secure status, performs bulk erase if needed, erases sectors at 4 KiB boundaries, programs up to 2048 bytes per transfer, checks write-in-progress/write-error flags, verifies programmed data, and soft-resets EzPort.
- The `reset` sysfs file directly reads or writes the reset GPIO under the same mutex.

## Dependencies

- Linux SPI core including ancillary SPI devices and locked bus operations.
- Firmware loader for `request_firmware("achc.bin")`.
- GPIO descriptor API for reset control.
- Device tree properties for multiple SPI chip selects through `reg`.
- Sysfs attribute groups and kernel delay helpers.

## Integration Points

- OF compatible `ge,achc` and SPI IDs `ge,achc`/`achc` bind the driver.
- The main SPI device's `reg` property must include a second entry for EzPort.
- User space controls flashing through `/sys/.../update_firmware` and reset state through `/sys/.../reset`.
- Firmware must be available to the kernel firmware loader under the fixed name `achc.bin`.

## Risks

- Firmware update is destructive and always uses a fixed firmware filename, so deployment tooling must manage firmware contents carefully.
- The driver uses reset and chip-select timing to enter programming mode; incorrect board wiring or timing can leave the device in normal mode or reset state.
- Secure-mode devices may skip verification after flashing if verification returns `-EACCES`.
- `ezport_flash_compare()` allocates `payload_size + 5` and uses fast-read dummy-byte semantics; off-by-one changes would compromise verification.
- Sysfs reset control can hold the device in reset if user space writes `1`.

## Test/Build Signals

- Build signal: compiles as an SPI driver using firmware loader, GPIO descriptors, and sysfs groups.
- Probe signal: missing second `reg` entry, failed ancillary SPI creation, or missing reset GPIO aborts probe.
- Runtime signal: writing `1` to `update_firmware` should show erase/program/verify behavior and return errors for missing firmware or EzPort status failure.
- Reset signal: reading and writing `reset` should reflect GPIO state changes under the mutex.

# Research: sources/linux/drivers/rtc/rtc-macsmc.c

## Purpose
This file implements the Apple SMC RTC driver. It derives wall-clock time from a 48-bit SMC counter plus a persistent NVMEM offset and updates time by rewriting that offset.

## Important APIs and Data Structures
`struct macsmc_rtc` stores the platform device, parent `struct apple_smc`, RTC device, and `rtc_offset` NVMEM cell. `macsmc_rtc_ops` provides only read and set time. Constants describe a 48-bit counter and a 32768 Hz fixed-point scale.

## Control Flow
Probe requires a device-tree node, obtains the Apple SMC from the parent MFD device, gets the `rtc_offset` NVMEM cell, allocates the RTC, sets a range based on signed 48-bit counter arithmetic shifted by 15, and registers the device. Reads fetch the `CLKM` SMC counter, read the NVMEM offset, add them, sign-extend from 48 bits, shift to seconds, and convert to `rtc_time`. Writes fetch the current counter and write a new offset so the requested second begins immediately.

## Dependencies
The driver depends on the Apple SMC MFD API, NVMEM consumer API, platform device binding, OF matching, RTC core, and signed bit-extension helpers.

## Integration Points
It binds to the MFD-created `macsmc-rtc` platform device when an `apple,smc-rtc` DT node exists. The persistent time base is not in the SMC counter itself; it is in an NVMEM cell named `rtc_offset`.

## Risks
`apple_smc_read()` must return exactly six bytes; short reads are treated as `-EIO`. The offset cell must be at least six bytes and writable for `set_time`. Endianness and memory layout of the copied 48-bit value rely on the local representation expected by the SMC/NVMEM contract. There is no alarm or wakeup support.

## Test and Build Signals
Build requires Apple SMC MFD, NVMEM consumer, OF, and RTC support. Runtime validation should include counter read length checks, NVMEM read/write success, time monotonicity after setting offset, range reporting, and graceful `-ENODEV` on machines without the DT node.

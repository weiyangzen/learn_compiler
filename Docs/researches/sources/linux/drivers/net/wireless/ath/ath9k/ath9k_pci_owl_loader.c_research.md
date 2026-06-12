# Research: sources/linux/drivers/net/wireless/ath/ath9k/ath9k_pci_owl_loader.c

## Purpose
`ath9k_pci_owl_loader.c` is a small PCI driver that initializes Atheros Owl emulation devices whose calibration/init data is not available early enough for a normal PCI quirk. It loads external EEPROM/calibration data from nvmem or firmware, writes encoded register values into the PCI device, removes the temporary device, and rescans the bus so the real ath9k device appears with the proper product ID.

## Important APIs/data structures
- Includes kernel module, completion, firmware, PCI, delay, platform, nvmem, and workqueue APIs.
- `struct owl_ctx` holds the target `pci_dev`, completion used by remove/wait logic, deferred work item, and optional nvmem cell.
- Constants: `EEPROM_FILENAME_LEN` for generated firmware names and `AR5416_EEPROM_MAGIC` for calibration-data validation.
- `ath9k_pci_fixup()` validates calibration data, maps BAR0, enables PCI memory/mastering, iterates register/value records, writes MMIO registers, restores PCI config, unmaps memory, and disables the temporary PCI device.
- `owl_rescan()` removes the emulation device and rescans the bus.
- `owl_fw_cb()` handles asynchronous firmware delivery.
- `owl_get_eeprom_name()` builds `ath9k-eeprom-pci-%s.bin` using the device name.
- `owl_nvmem_work()` and `owl_nvmem_probe()` implement the nvmem-first loading path.
- `owl_probe()` enables the temporary PCI device, allocates context, starts nvmem loading or firmware loading, and stores driver data.
- `owl_remove()` waits until the asynchronous load path has signaled completion.
- `owl_pci_table` matches Atheros vendor devices `0xff1c` and `0xff1d`; `owl_driver` registers through `module_pci_driver()`.

## Control flow
Probe starts with `pci_enable_device()`, context allocation, completion initialization, and `pci_set_drvdata()`. It first tries `owl_nvmem_probe()`: if a calibration nvmem cell exists, work is scheduled and probe returns. The work function completes the wait condition, reads the cell, calls `ath9k_pci_fixup()`, frees the buffer, and rescans the bus. If nvmem is absent or unsupported, probe generates a firmware filename and calls `request_firmware_nowait()`. The firmware callback completes the wait condition, applies the same fixup if data was received, rescans, and releases firmware. Remove waits for the completion before clearing driver data so asynchronous paths do not outlive the context.

## Dependencies
- Depends on the Linux PCI subsystem for matching, config-space access, BAR mapping, bus removal, and bus rescan.
- Depends on firmware loader APIs for asynchronous EEPROM file delivery.
- Depends on nvmem consumer APIs for device-tree/platform-provided calibration data.
- Depends on the calibration data format: a 16-bit magic value followed by packed records of 16-bit register offset, 16-bit low value, and 16-bit high value, ending with register `0xffff`.
- Uses endian helpers `swab16()` and `swahb32()` when the magic indicates byte-swapped calibration data.

## Integration points
- Integrates before the normal ath9k PCI driver by handling temporary Owl IDs `0xff1c` and `0xff1d`.
- Generated firmware names intentionally match the ath9k init naming pattern: `ath9k-eeprom-pci-<device>.bin`.
- The rescan path is the handoff: after fixup, the temporary emulation device is removed and PCI enumeration should rediscover the device as the real ath9k hardware.

## Risks
- `ath9k_pci_fixup()` writes MMIO values directly from external calibration data; validation only checks size, alignment, magic, and terminator traversal, so malformed but magic-valid data can program arbitrary device registers within the encoded offsets.
- Completion is signaled before firmware/nvmem processing finishes, so remove can stop waiting while fixup/rescan work is still executing. The current code relies on the callback/work lifetime and PCI removal sequencing remaining benign.
- Pointer bounds in the packed-record loop are sensitive because records are parsed from raw `u16` data and compared against `cal_end`.
- Rescanning/removing the bus device during probe-time asynchronous work can interact poorly with other PCI users if locking or device lifetime assumptions change.

## Test/build signals
- Build signal: module compiles with PCI, firmware loader, nvmem, workqueue, and Atheros PCI ID definitions available.
- Runtime signal: on affected hardware, the temporary Owl PCI ID appears, nvmem or firmware calibration data is accepted, the fixup writes complete, the bus rescans, and the real ath9k device probes afterward.
- Failure-path validation should cover missing firmware, absent nvmem cell, invalid magic, too-small/too-large/odd calibration sizes, swapped-endian data, and removal while asynchronous loading is pending.

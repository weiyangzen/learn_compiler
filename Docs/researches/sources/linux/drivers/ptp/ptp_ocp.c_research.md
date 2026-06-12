# Research: sources/linux/drivers/ptp/ptp_ocp.c

## Purpose

This file implements the Open Compute Project TimeCard PCI driver and related board variants from Meta/Celestica, Orolia ART, and ADVA. It registers a PHC, exposes timestamp/PPS/signal/frequency resources, creates a `timecard` class device with sysfs and debugfs controls, manages serial/I2C/SPI child devices, supports firmware flashing through devlink, and registers DPLL objects for SMA connector state.

## Important APIs/Data Structures

- `struct ptp_ocp` is the central state object, containing the PCI device, class device, mapped register blocks, PTP clock info, child platform devices, serial ports, firmware/eeprom metadata, signal generator state, SMA connector state, devlink/DPLL state, and delayed sync work.
- Register layout structs model clock, TOD, timestamp, PPS, signal, frequency, GPIO/SMA, IRIG, DCF, image, and board configuration blocks.
- `struct ocp_resource` tables describe each board variant's memory, IRQ, serial, I2C, SPI, external timestamp, and board-initialization resources.
- `ptp_ocp_clock_info` defines PHC gettimex, settime, adjtime, null adjfine/adjphase, enable, pin verify, PPS, six external timestamp channels, five periodic outputs, and strict rising-edge external timestamp support.
- `struct ocp_sma_op` abstracts board-specific SMA selection get/set behavior for Facebook-style, ART, ADVA, and ADVA-X1 boards.
- Devlink operations implement firmware flash update and device info reporting; DPLL operations expose lock status and SMA pin frequency/direction/state.

## Control Flow

- Module init creates debugfs root, registers the `timecard` class, registers an I2C bus notifier, and registers the PCI driver.
- PCI probe allocates a devlink-private `struct ptp_ocp`, enables PCI, initializes the class device and IDR ID, allocates MSI/MSI-X vectors, registers board resources from the matched resource table, registers the PHC, creates sysfs/debugfs links, registers devlink, creates a DPLL device, registers SMA pins, and starts delayed sync work.
- Board initialization sets flash/eeprom metadata, firmware capability bits, SMA operations, signal/frequency counts, TOD/NMEA/signal defaults, sysfs groups, pin descriptors, and finally initializes the PHC servo/register block.
- PHC reads request a hardware time latch and read system pre/post timestamps; PHC settime and adjtime temporarily select the register clock source and issue hardware adjust commands.
- PTP enable dispatches external timestamp, PPS, and PEROUT requests to registered external sources or signal generators.
- Timestamp and PPS IRQs emit `PTP_CLOCK_EXTTS` and `PTP_CLOCK_PPS`; signal IRQs disable failed generators.
- Remove cancels sync work, unregisters DPLL pins/device, unregisters devlink, tears down debugfs/sysfs, unregisters external sources, serial ports, child platform devices, clocks, IRQ vectors, PHC, pin config, and the class device.

## Dependencies

- PCI, MSI/MSI-X, devlink, DPLL, PTP core, PPS lookup, debugfs, sysfs, class device, IDR, delayed work, timers, spinlocks, and firmware APIs.
- Serial 8250 registration for GNSS/MAC/NMEA UARTs.
- Platform I2C/SPI device creation for Xilinx/Ocores I2C controllers and SPI flash.
- MTD and nvmem for firmware flashing and EEPROM reads/writes.
- Board-specific resource tables embedded in this file select register offsets, child device definitions, and initialization functions.

## Integration Points

- Userspace PHC tools use the registered `/dev/ptpN`; the `timecard/ocpN` class device links to the PTP and PPS devices.
- Sysfs exposes SMA routing, clock source, serial number, GNSS sync, UTC/TAI offset, timestamp window adjustment, TOD correction, signal generator controls, frequency measurement controls, and board-specific binary EEPROM regions.
- Debugfs `timecard/ocpN/summary` and optional `tod_status` provide consolidated board state.
- Devlink handles firmware image validation/flashing and reports running firmware, serial number, and board ID.
- DPLL netlink exposes the clock lock state and SMA pin frequency/direction controls.
- I2C bus notifier creates/removes a class-device symlink to the dynamically registered I2C adapter.

## Risks

- Probe and detach have a wide resource surface; partial initialization must unwind PCI, class, devlink, DPLL, child platform devices, IRQs, serial ports, and sysfs/debugfs consistently.
- SMA routing is board-specific and constrained by fixed direction/function bits; sysfs, pin verify, and DPLL operations must remain consistent.
- Firmware flashing validates headers, PCI IDs, size, and CRC, but writes through MTD block erase/write loops; interruption or wrong flash offset would be high impact.
- Signal generator programming validates period, duty, phase, and start time relative to the current PHC; stale starts or invalid duty/pulse values are rejected.
- The watchdog clears drift on GNSS supervisor errors and updates UTC offset from TOD status; mistakes can affect synchronization and leap/TAI distribution.
- Time read accuracy depends on PCI timing estimation and `ts_window_adjust`; bad adjustment skews system timestamp windows.

## Test/Build Signals

- Build signal: requires PTP, PCI, devlink, DPLL, serial 8250, I2C/SPI platform data, MTD, nvmem, and debugfs-related APIs.
- Probe signal: supported PCI IDs should create a `timecard` class device, `/dev/ptpN`, sysfs `ptp` and `pps` links, and debugfs summary.
- PHC signal: `gettimex64`, settime, small/coarse adjtime, PPS, EXTTS, and PEROUT requests should exercise distinct hardware paths.
- Board signal: sysfs groups should match firmware capability bits and board variant resource tables.
- Devlink signal: `info_get` should report firmware and EEPROM identity when nvmem is available; flash update should reject bad magic, PCI IDs, sizes, or CRCs.
- DPLL signal: SMA pins should register with frequency/direction operations and delayed sync work should notify lock-state changes.

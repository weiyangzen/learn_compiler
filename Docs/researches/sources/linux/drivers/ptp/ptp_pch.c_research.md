# Research: sources/linux/drivers/ptp/ptp_pch.c

## Purpose

This file implements the EG20T PCH IEEE 1588 PCI timer as a PTP hardware clock. It provides basic PHC time/frequency adjustment, two external timestamp channels, interrupt delivery, and exported helper functions for companion Ethernet timestamp code.

## Important APIs/Data Structures

- `struct pch_ts_regs` models the PCH 1588 register block.
- `struct pch_dev` stores mapped registers, PTP clock info, enabled external timestamp flags, IRQ, PCI device, and register spinlock.
- `ptp_pch_caps` defines the PHC named `PCH timer` with `adjfine`, `adjtime`, `gettime64`, `settime64`, and `enable`.
- Exported helpers include `pch_ch_control_write()`, `pch_ch_event_read/write()`, `pch_src_uuid_lo/hi_read()`, `pch_rx_snap_read()`, `pch_tx_snap_read()`, and `pch_set_station_address()`.

## Control Flow

- PCI probe enables the device, maps BAR 1, registers the PTP clock, initializes the register lock, requests a shared IRQ, stores driver data, resets the hardware block, programs the default addend/target/event state, enables Ethernet timestamping, and optionally programs the station address module parameter.
- The ISR reads the event register, acknowledges second/nanosecond external timestamp events, emits `PTP_CLOCK_EXTTS` for enabled channels, and ignores the always-set target-time-pending bit by acknowledging it.
- `adjfine()` computes a new addend using `adjust_by_scaled_ppm()` and writes it to hardware.
- `adjtime()`, `gettime64()`, and `settime64()` serialize 64-bit system-time register access under `register_lock`.
- `enable()` only supports external timestamp index 0 and 1 by toggling local enable flags.
- Remove frees the IRQ and unregisters the PTP clock; pcim/devm cleanup handles mapped/enabled PCI resources.

## Dependencies

- PCI device infrastructure and BAR mapping helpers.
- PTP core APIs and event delivery.
- Non-atomic 64-bit MMIO helpers for split high/low and low/high register access.
- MAC parsing helper `mac_pton()` for the station module parameter.
- Companion users of the exported PCH helper symbols.

## Integration Points

- Userspace sees a PHC with two external timestamp channels and no PPS or programmable pins.
- The `station` module parameter configures the IEEE 1588 station MAC address.
- External Ethernet/CAN timestamping code can call exported helpers to read snapshots and channel metadata.
- The PCI ID table binds Intel vendor ID with device ID `0x8819`.

## Risks

- The register block stores time in hardware ticks shifted by `TICKS_NS_SHIFT`; every read/write must consistently shift to/from nanoseconds.
- The ISR uses the same timestamp register for both external timestamp channels in this implementation, so channel semantics depend on hardware behavior.
- Exported helpers assume `pci_get_drvdata()` returns a live `pch_dev`; callers must not race with remove.
- Station address parsing writes a packed 64-bit MAC value into station registers; invalid strings are rejected but byte ordering is hardware-sensitive.

## Test/Build Signals

- Build signal: requires PCI, PTP clock core, non-atomic 64-bit IO helpers, and the public PCH timestamp header.
- Probe signal: device `PCI_VENDOR_ID_INTEL:0x8819` should register a `PCH timer` PHC and request the shared IRQ.
- Runtime signal: PHC get/set/adj operations should update the hardware system time and addend register.
- EXTTS signal: enabling indices 0 or 1 then generating hardware events should deliver `PTP_CLOCK_EXTTS`.
- Module parameter signal: non-default `station=` should either program successfully or log invalid address errors.

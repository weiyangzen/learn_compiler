# Research: sources/linux/drivers/i2c/busses/i2c-nforce2.c

## Purpose
This file implements the PCI SMBus driver for NVIDIA nForce2/3/4/5xx chipsets. It registers up to two SMBus adapters per PCI device, performs SMBus protocol transactions through I/O port registers, handles legacy non-standard base-address registers, and disables a known unsafe second channel on one DMI-matched board.

## Important APIs/Data Structures
- `struct nforce2_smbus` contains one adapter, I/O base, region size, block-operation capability, and abort capability.
- Register macros map the ACPI SMBus EC-like register model: protocol, status, address, command, data, block count, abort status, and control.
- Protocol bits cover quick, byte, byte-data, word-data, block-data, read/write, and PEC.
- `nforce2_access()` is the `.smbus_xfer` implementation; `nforce2_func()` advertises capabilities based on `blockops`.
- `nforce2_ids` lists the supported NVIDIA PCI device IDs.

## Control Flow
PCI probe allocates two `nforce2_smbus` objects, enables block operations and abort support for selected device IDs, probes SMBus channel 1 from BAR 4 or legacy config register `0x50`, and probes SMBus channel 2 from BAR 5 or legacy config register `0x54` unless the DMI blacklist disables it. Each channel checks ACPI region ownership, requests the I/O region, initializes an adapter, and registers it.

SMBus access builds the protocol byte from transaction size, direction, and optional PEC. It writes command/data/count registers as needed, writes the 7-bit address shifted into the SMBus address register, starts the operation by writing the protocol register, then polls status for up to 100 ms. On timeout it optionally issues an abort command and waits for abort completion. Successful reads copy byte, word, or block data out of the data registers and validate block lengths.

Removal deletes any registered adapters, releases their I/O regions, and frees the two-channel allocation.

## Dependencies
- Linux PCI, I2C/SMBus, DMI, ACPI region checking, I/O port, delay, and allocation APIs.
- NVIDIA PCI IDs for nForce SMBus devices.
- DMI match for `DFI Corp,LTD` / `LP UT NF4 Expert` to disable SMB2.

## Integration Points
- Registers adapters in `I2C_CLASS_HWMON` for hardware-monitoring SMBus clients.
- Uses `acpi_check_region()` before requesting I/O ports to avoid conflicting with ACPI-owned regions.
- Supports both standard PCI BAR-based resources and older chipset-specific config-word base addresses.
- Block transaction and abort capabilities are per-channel flags set from PCI device ID.

## Risks
- This is SMBus-only; it does not implement arbitrary I2C `.xfer`.
- Polling status waits for a nonzero status byte, then requires DONE and no error status bits; hardware that leaves stale status could produce misleading results.
- Abort is available only on selected chipsets; timeouts on others cannot reset the bus from this driver.
- Block writes loop over the full SMBus block maximum rather than the requested length, so data registers beyond the logical payload are still written from the caller block buffer.
- The comment assumes only one nForce2 device with two SMBus interfaces; multiple devices would still allocate per PCI device but platform assumptions may be old.

## Test/Build Signals
- Builds as GPL PCI driver `nForce2_smbus`.
- Probe diagnostics include PCI config read errors, ACPI region conflicts, I/O region request failures, adapter registration failures, DMI channel disable, and no-channel-found `-ENODEV`.
- Runtime diagnostics include SMBus timeout, failed transaction status, abort failure, unsupported transaction, and invalid block sizes.
- Tests should cover both BAR and legacy base discovery, one-channel and two-channel registration, DMI blacklist behavior, quick/byte/word/block operations, PEC protocol bit, timeout with and without abort, and removal cleanup.

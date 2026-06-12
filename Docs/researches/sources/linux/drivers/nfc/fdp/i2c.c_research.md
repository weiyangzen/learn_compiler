# Research: sources/linux/drivers/nfc/fdp/i2c.c

## Purpose
This file implements the I2C transport for Intel Fields Peak FDP NFC controllers. It handles GPIO reset/power sequencing, FDP I2C length/LRC framing, IRQ-driven reads, platform property parsing, ACPI matching, and registration of the NCI core through `fdp_nci_probe`.

## Important APIs/Data Structures
The I2C driver is `fdp_nci_i2c_driver`, with `fdp_nci_i2c_probe` and `fdp_nci_i2c_remove`. PHY operations are `fdp_nci_i2c_write`, `fdp_nci_i2c_enable`, and `fdp_nci_i2c_disable` in `i2c_phy_ops`. The transport state is `struct fdp_i2c_phy` from `fdp.h`.

Important constants define two-byte length headroom, one-byte LRC tailroom, minimum and maximum FDP payload sizes, power GPIO values, and device properties `clock-type`, `clock-freq`, and `fw-vsc-cfg`.

## Control Flow
Probe verifies I2C functionality and IRQ presence, allocates `fdp_i2c_phy`, stores it as client data, initializes the next read size, requests a threaded rising-edge IRQ, installs ACPI GPIO mappings, gets the `power` GPIO, reads clock/vendor properties, and calls `fdp_nci_probe` with the I2C PHY ops and framing sizes.

Writes prepend a little-endian length, append XOR LRC, send over I2C, retry once on standby-style `-EREMOTEIO`, latch short writes as hard faults, then restore the skb by removing framing. Reads use a two-stage state machine: first read the current expected packet, interpret zero length markers as a next-size announcement, otherwise allocate an skb, verify LRC, remove framing, and pass the skb to `nci_recv_frame` from the IRQ thread. Corrupt reads reset the expected size and flush pending I2C bytes.

## Dependencies
The file depends on I2C core APIs, threaded IRQs, ACPI GPIO mapping, GPIO consumer APIs, generic device properties, delays, NFC/NCI receive APIs, and the FDP core exported probe/remove functions.

## Integration Points
The FDP core calls the transport through `nfc_phy_ops`; the transport delivers received frames to the NCI core through `nci_recv_frame`. ACPI ID `INT339A` binds supported platforms. Firmware clock and vendor settings are passed through to `fdp.c` post-setup logic.

## Risks
I2C framing recovery depends on `next_read_size`; corrupted packets force a reset to the minimum size and flush reads, but bad hardware could leave the stream desynchronized. The write path mutates the skb while sending and must always restore it. `hard_fault` stops future writes after a short write but read-side hard faults are not latched in the same way. Platform property parsing uses a variable-length `fw-vsc-cfg` byte array where the first byte is treated as length; malformed properties can disable VSC handling.

## Test/Build Signals
Build requires `CONFIG_NFC_FDP_I2C`, I2C, GPIO, ACPI property support as applicable, and the FDP core. Runtime signals include binding to ACPI `INT339A`, successful power GPIO acquisition, IRQ registration, reset pulse on enable/disable, valid LRC-framed reads, NCI frames reaching the core, and correct behavior after standby retries, LRC errors, and short I2C transfers.

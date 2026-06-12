# Research: sources/linux/drivers/scsi/fnic/vnic_devcmd.h

## Purpose
This header defines the Cisco vNIC firmware command ABI, including command encoding, command numbers, status/error values, notification and firmware-info buffers, and devcmd2 ring/result descriptors.

## Important APIs/Data Structures
Command macros `_CMDC`, `_CMDCNW`, `_CMD_DIR`, `_CMD_FLAGS`, `_CMD_VTYPE`, and `_CMD_N` pack and decode direction, flags, vNIC type, and command number. `enum vnic_devcmd_cmd` enumerates firmware operations such as firmware info, device spec, stats, packet filter, MAC/address, notify, open/init/enable/disable, reset status, capability, VLAN, and `CMD_INITIALIZE_DEVCMD2`. Structures include `vnic_devcmd_fw_info`, `vnic_devcmd_notify`, `vnic_devcmd_provinfo`, MMIO `vnic_devcmd`, WQ descriptor `vnic_devcmd2`, and `devcmd2_result`.

## Control Flow
`vnic_dev.c` stages args according to `_CMD_DIR`, writes either the MMIO command register or a devcmd2 WQ descriptor, then reads status/results according to the command direction and flags. NOWAIT commands skip result polling.

## Dependencies
This is an ABI header consumed by vNIC device code and firmware. It depends on fixed-size integer types and consistent little-endian/MMIO handling in callers.

## Integration Points
FNIC uses these commands for device lifecycle, stats, notification, MAC/filter control, and devcmd2 setup. The same ABI vocabulary is shared with Cisco ENIC-style code, hence command types include ENET, FC, SCSI, and ALL.

## Risks
Command values are firmware ABI and must not be renumbered. Error values differ between firmware and host errno; translation occurs in `vnic_dev.c`. Devcmd2 result color handling depends on `DEVCMD2_RING_SIZE` and descriptor size staying synchronized with hardware.

## Test/Build Signals
Builds validate enum users. Runtime signals include successful command capability checks, no unknown-command errors except tolerated capability probes, and valid notify checksums.

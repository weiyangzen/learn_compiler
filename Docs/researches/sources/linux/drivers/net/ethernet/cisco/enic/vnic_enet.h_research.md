# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_enet.h

## Purpose
This header defines the ENIC device-specific Ethernet configuration block read from firmware and its feature/interrupt-mode flags.

## Important APIs/Data Structures
- `struct vnic_enet_config` contains feature flags, WQ/RQ descriptor counts, MTU, interrupt timer/mode, loop tag, ARFS count, max ring sizes, and RDMA reserved key.
- `VENETF_*` bits advertise TSO, LRO, checksum, RSS hash modes, loopback, and VXLAN support.
- `VENET_INTR_TYPE_*` and `VENET_INTR_MODE_*` define firmware interrupt preferences.

## Control Flow
No code executes here. `enic_get_vnic_config()` reads fields by offset and then uses the flags to configure netdev features and firmware NIC settings elsewhere.

## Dependencies
Relies on fixed-width Linux integer types. Consumers depend on struct offsets matching firmware's device-specific region.

## Integration Points
Used by ENIC resource setup, feature enablement, RSS configuration, interrupt selection, and logging.

## Risks
Changing field order or sizes breaks firmware `CMD_DEV_SPEC` offset reads. Some fields are legacy or reserved, so additions must preserve the ABI.

## Test/Build Signals
Build checks consumers. Runtime dev_info configuration logs and successful feature negotiation indicate correct interpretation.

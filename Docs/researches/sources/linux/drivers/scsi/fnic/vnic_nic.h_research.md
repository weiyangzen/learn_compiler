# Research: sources/linux/drivers/scsi/fnic/vnic_nic.h

## Purpose
This header provides the packed NIC configuration bit layout and helper for vNIC NIC offload/RSS/VLAN settings.

## Important APIs/Data Structures
The `NIC_CFG_*` masks and shifts define fields for RSS default CPU, hash type, hash bits, base CPU, RSS enable, TSO IPID split, and ingress VLAN stripping. `vnic_set_nic_cfg()` packs caller-provided field values into a single `u32`.

## Control Flow
Higher-level device initialization builds a `nic_cfg` word with `vnic_set_nic_cfg()` and sends it to firmware/device command paths, typically through `CMD_NIC_CFG` from `vnic_devcmd.h`.

## Dependencies
The helper uses Linux integer types and relies on `vnic_devcmd.h`/`vnic_dev.c` consumers to actually submit the resulting configuration.

## Integration Points
Although FNIC is a Fibre Channel over Ethernet driver, this NIC config word participates in the shared Cisco vNIC firmware ABI inherited from ENIC/FNIC code.

## Risks
Each field is masked before shifting, so out-of-range inputs are silently truncated. Callers must know hardware-supported RSS/offload combinations.

## Test/Build Signals
Compile coverage validates the inline helper. Runtime validation is indirect through successful device initialization and absence of firmware command errors when NIC config is applied.

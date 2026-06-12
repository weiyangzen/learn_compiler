# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_nic.h

## Purpose
This header defines packed NIC configuration bits sent to ENIC firmware, especially RSS and VLAN strip/offload controls.

## Important APIs/Data Structures
- Bit masks and shifts cover RSS default CPU, hash type, hash bits, base CPU, RSS enable, TSO IPID split, and ingress VLAN strip enable.
- `NIC_CFG_RSS_HASH_TYPE_*` enumerates supported protocol hash classes.
- `vnic_set_nic_cfg()` packs caller fields into a 32-bit firmware value.

## Control Flow
The inline helper masks each input field and shifts it into `*nic_cfg`; callers then pass the packed value to `CMD_NIC_CFG` or `CMD_NIC_CFG_CHK`.

## Dependencies
Uses fixed-width integer types and firmware command semantics from `vnic_devcmd.h` consumers.

## Integration Points
`enic_set_nic_cfg()` uses this header before issuing firmware NIC config commands. Capability queries in `vnic_dev_capable_rss_hash_type()` decode these same fields.

## Risks
Because invalid values are masked rather than rejected, callers must validate policy before packing. Hash-type compatibility varies by firmware and is checked separately for UDP RSS.

## Test/Build Signals
Build validates inline use. Runtime RSS distribution, VLAN stripping, and command success are the useful signals.

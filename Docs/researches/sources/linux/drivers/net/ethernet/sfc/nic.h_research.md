# Research: sources/linux/drivers/net/ethernet/sfc/nic.h

## Purpose
This header defines EF10-era NIC-specific constants and private state used by SFC hardware-family code. It extends the common NIC interface with PHY type IDs, EF10 MAC/stat indexes, PIO buffer limits, EF10 private data, and exported NIC type descriptors.

## Important APIs/Data Structures
- `PHY_TYPE_*` constants identify firmware-reported PHY models.
- `EF10_STAT_*` enumerators define the EF10 hardware/statistics array layout, starting after `GENERIC_STAT_COUNT`.
- `EF10_TX_PIOBUF_COUNT` fixes the maximum PIO buffer handles tracked per function.
- `struct efx_ef10_nic_data` stores EF10 private state including MCDI DMA buffer, VI allocation, PIO mappings and handles, stats scratch space, workaround flags, datapath capabilities, PF/VF identity, vport MAC, VLAN/tunnel tracking, and licensed feature bits.
- `efx_ef10_tx_tso_desc()` is declared for EF10 TSO descriptor construction.
- `efx_hunt_a0_nic_type`, `efx_hunt_a0_vf_nic_type`, and `efx_x4_nic_type` are exported NIC type instances.

## Control Flow
The header has no runtime control flow. It supplies structure layout and external declarations consumed by EF10, Hunt, X4, stats, PTP, SR-IOV, and TX code.

## Dependencies
It includes `nic_common.h` and `efx.h`, pulling in common queue/NIC types and driver helpers. Conditional SR-IOV fields depend on `CONFIG_SFC_SRIOV`.

## Integration Points
EF10-family implementation files allocate and populate `struct efx_ef10_nic_data` as `efx->nic_data`. Stats code indexes `stats[EF10_STAT_COUNT]`; PTP checks `licensed_features`; MCDI and datapath code use capability and workaround fields; NIC probe code publishes the `efx_nic_type` instances declared here.

## Risks
The EF10 stats enum is a shared contract between firmware DMA layout, descriptor tables, and ethtool reporting. Private data layout changes can affect multiple subsystems. Conditional VF fields require users to guard access consistently. PIO and VI fields are reset/reboot-sensitive, as reflected by the `must_restore_*` flags.

## Test/Build Signals
Compilation of EF10/Hunt/X4 objects is the basic signal. Runtime coverage should include EF10 probe, stats reporting, PTP timestamp licensing behavior, SR-IOV builds when enabled, TSO offload, PIO setup/restore, and MC reboot recovery paths that refresh capability and v-switching state.

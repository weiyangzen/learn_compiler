# Research: sources/linux/drivers/scsi/bfa/bfa_defs_svc.h

## Purpose

`bfa_defs_svc.h` defines service-layer data contracts shared by IOCFC, firmware statistics, QoS, BB credit recovery, FCoE, FCP initiator statistics, physical port configuration/attributes/statistics, LUN masking, CEE/DCBX/LLDP, remote-port AENs, and AEN queue entries. It sits between low-level adapter definitions and FCS/driver consumers.

## Important APIs/Data Structures

- IOCFC config includes `struct bfa_iocfc_intr_attr_s`, `struct bfa_iocfc_fwcfg_s`, `struct bfa_iocfc_drvcfg_s`, and `struct bfa_iocfc_cfg_s`.
- Firmware statistics include IOIM/TIO stats, IO aggregate stats, port FPG/LKSM/SNSM/PHYSM/FIP/FCoE/LPSM stats, FC/FCoE port stats, IOCFC stats, FC exchange stats, trunk/aport/mac/CT/RDS stats, and the aggregate `struct bfa_fw_stats_s`.
- IOCFC attributes are exposed through `struct bfa_iocfc_attr_s`.
- QoS definitions include `enum bfa_qos_state`, `enum bfa_qos_priority`, default bandwidth enums, `struct bfa_qos_bw_s`, `struct bfa_qos_attr_s`, VC records, and QoS stats.
- BB credit recovery uses `enum bfa_bbcr_state`, `enum bfa_bbcr_err_reason`, and `struct bfa_bbcr_attr_s`.
- FCoE counters are collected in `struct bfa_fcoe_stats_s`; `union bfa_fcport_stats_u` chooses QoS or FCoE stats.
- FCP initiator statistics include `struct bfa_fcpim_del_itn_stats_s`, `struct bfa_itnim_iostats_s`, latency buckets, and IO profile records.
- Port service definitions include `enum bfa_port_states`, `enum bfa_port_type`, `enum bfa_port_topology`, `enum bfa_port_opmode`, link state/reason enums, `struct bfa_port_cfg_s`, `struct bfa_port_attr_s`, `struct bfa_port_link_s`, trunk attributes, and FC/Ethernet port stats.
- LUN masking uses `struct bfa_lun_mask_s`, `struct bfa_lunmask_cfg_s`, and state enums.
- CEE/DCBX/LLDP uses `struct bfa_cee_lldp_cfg_s`, `struct bfa_cee_dcbx_cfg_s`, `struct bfa_cee_attr_s`, and `struct bfa_cee_stats_s`.
- AEN integration uses `enum bfa_rport_aen_event`, `struct bfa_rport_aen_data_s`, `union bfa_aen_data_u`, and `struct bfa_aen_entry_s`.

## Control Flow

This file is mainly declarative, but its structures model several runtime flows:

1. The driver seeds `struct bfa_iocfc_cfg_s`; `bfa_core.c` copies it into IOCFC state and sends its firmware/driver counts to firmware.
2. Firmware and driver update stats structures as IO, link, FIP, CEE, QoS, trunk, and error paths execute.
3. Physical port state flows through enabling, link down/up, disabling, IOC down/disabled, firmware mismatch, FAA misconfiguration, and D-port modes using `enum bfa_port_states`.
4. Link status flows through `struct bfa_port_link_s`, whose union carries loop info, BBCR info, QoS/trunk VC attributes, or FCF information depending on topology/protocol.
5. LUN mask states move between inactive, active, fetched, disabled, enabled, min config, and uninitialized.
6. AEN producers fill typed event payloads in `union bfa_aen_data_u` and enqueue `struct bfa_aen_entry_s` records.

## Dependencies

The header includes `bfa_defs.h`, `bfa_fc.h`, and `bfi.h`. It depends on FC wire types, adapter status/port speed definitions, BFI firmware message definitions, Linux SCSI netlink vendor ID macros, `list_head`, endian types, and packed structure layout.

## Integration Points

`bfa.h` includes this file for IOCFC configuration and attributes, LUN mask accessors, and status/config types. `bfa_core.c` uses IOCFC config, interrupt coalescing, firmware config, port state attributes, FAA-related status values, and boot/PBC data surfaced through firmware responses. `bfa_defs_fcs.h` depends on remote-port HAL stats and QoS attributes from this file.

Management and diagnostic layers integrate through the many stats and attributes structures, while firmware integration depends on exact field sizes, endian annotations, and packed layout for config and stats exchange.

## Risks

- Many structures are firmware or user ABI surfaces. Layout, packing, and enum values should be treated as stable.
- Some fields are endian-annotated (`__be16`, `__be32`) while many counters are host-endian. Callers must not blindly copy between firmware buffers and host-facing records.
- `struct bfa_port_link_s` contains nested unions; consumers must know which union member is valid for the current port/link mode.
- Large statistics structures are prone to partial copy, reset, or version skew bugs.
- Duplicate `MAX_LUN_MASK_CFG` definitions appear in the file, so edits should avoid diverging values.
- `BFAD_NL_VENDOR_ID` relies on SCSI netlink constants from the broader driver environment.

## Test/Build Signals

Build signals include clean inclusion from `bfa.h`, `bfa_defs_fcs.h`, and modules using BFI and FC types. Runtime signals include successful IOCFC config exchange, accurate interrupt coalescing attributes, correct port/link state reporting, valid QoS/BBCR/LUN mask data, coherent firmware stats snapshots, and AEN records with the expected category-specific payload. Layout-sensitive tests should compare `sizeof` and field offsets for firmware-facing packed records where possible.


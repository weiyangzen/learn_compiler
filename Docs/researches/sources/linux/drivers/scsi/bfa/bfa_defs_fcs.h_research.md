# Research: sources/linux/drivers/scsi/bfa/bfa_defs_fcs.h

## Purpose

`bfa_defs_fcs.h` defines Fibre Channel Services data contracts above the lower HAL/IOCFC layer. It describes virtual fabric state, local port configuration and statistics, virtual port state/statistics, remote port state/attributes/statistics, and IT nexus state/attributes/statistics. The file is shared by frame-building and FCS-related modules that need common management-visible structures.

## Important APIs/Data Structures

- `enum bfa_vf_state`, `struct bfa_vf_stats_s`, and `struct bfa_vf_attr_s` describe virtual fabric login, authentication, online, isolation, and statistics.
- `BFA_FCS_MAX_LPORTS`, `BFA_SYMNAME_MAXLEN`, and `struct bfa_lport_symname_s` define local-port scale and symbolic naming limits.
- `enum bfa_lport_role` currently exposes `BFA_LPORT_ROLE_FCP_IM` for FCP initiator local ports.
- `struct bfa_lport_cfg_s` carries PWWN/NWWN, port and node symbolic names, role flags, preboot vport marker, and an opaque tag.
- `enum bfa_lport_state`, `enum bfa_lport_type`, and `enum bfa_lport_offline_reason` describe local-port lifecycle and offline causes.
- `struct bfa_lport_stats_s` aggregates name-server, management-server, RSCN, unsolicited-frame, ELS, and remote-port retry/delete counters.
- `struct bfa_lport_attr_s` combines state, PID, config, topology, loopback, fabric name/IP, FPMA MAC, and auth state.
- `enum bfa_vport_state`, `struct bfa_vport_stats_s`, and `struct bfa_vport_attr_s` extend local-port records for NPIV/vport creation, FDISC, deletion, LOGO, and error paths.
- `enum bfa_rport_state`, `enum bfa_rport_function`, `struct bfa_rport_stats_s`, `struct bfa_rport_attr_s`, and remote link statistics/qualifier records define remote port behavior.
- `enum bfa_itnim_state`, `struct bfa_itnim_stats_s`, and `struct bfa_itnim_attr_s` describe FCP initiator-target nexus PRLI/online/offline behavior and retry/REC capabilities.

## Control Flow

This header is declarative. Its enums mirror state-machine progress in FCS modules:

1. A virtual fabric starts uninitialized or link-down, sends FLOGI, may authenticate, and becomes online or no-fabric/isolated.
2. A local port sends FDISC or becomes online/offline depending on physical or virtual port context.
3. A vport progresses from created/offline through FDISC send/wait/retry to online, deletion, cleanup, LOGO, or error.
4. A remote port moves through discovery and login states such as PLOGI, ADISC, LOGO, NS query, and online/offline.
5. An IT nexus moves through PRLI send/sent/retry, online/offline callback staging, and final online role state.

The actual transitions are implemented outside this file, but these state values are the stable reporting and integration vocabulary.

## Dependencies

The file includes `bfa_fc.h` for Fibre Channel wire types, PIDs, WWNs, class-of-service, and symbolic names, and `bfa_defs_svc.h` for shared service definitions including QoS and remote-port HAL stats. This creates a layered type dependency from FCS records down to FC protocol layouts and service/port attributes.

## Integration Points

`bfa_fcbuild.h` includes this header for `enum bfa_lport_role` used by PRLI and name-server frame builders. Management APIs and AEN paths use the attribute and statistics structures to expose virtual fabric, local port, remote port, vport, and IT nexus state.

The remote-port attribute structure integrates lower HAL state (`struct bfa_rport_hal_stats_s` from service definitions), QoS attributes, assigned/operating speeds, and target/initiator function flags.

## Risks

- State enum values may be consumed by user-space tooling or management layers; renumbering or aliasing can break interpretation.
- `BFA_FCS_VPORT_CREATED` and `BFA_FCS_VPORT_OFFLINE` both have value `1`, which may be intentional compatibility but can obscure state reporting.
- Large statistics structures aggregate counters from many code paths. Adding/removing fields affects ABI and zero/copy logic.
- `struct bfa_lport_cfg_s` embeds fixed-size symbolic names and tags; truncation and padding must be handled consistently by callers.
- Remote-port and IT nexus records depend on service-level QoS and HAL stats definitions, so include cycles or type changes can ripple through builds.

## Test/Build Signals

Build signals include clean inclusion from `bfa_fcbuild.h` and any FCS modules without incomplete type errors. Runtime validation should check management queries for VF/lport/vport/rport/itnim attributes, counter updates during FLOGI/FDISC/PLOGI/PRLI/RSCN/LOGO flows, and stable interpretation of state enum values. Tests that parse or emit PRLI should also verify the role values consumed by `bfa_fcbuild.c`.


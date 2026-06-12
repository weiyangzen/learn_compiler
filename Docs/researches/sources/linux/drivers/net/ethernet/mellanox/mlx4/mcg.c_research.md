# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/mcg.c

## Purpose

`mcg.c` implements mlx4 multicast, unicast steering, promiscuous steering, and device-managed flow steering attach/detach operations. It handles both legacy firmware multicast group table programming through MGM/AMGM entries and modern device-managed flow steering (DMFS) through network transition rules.

The file is responsible for translating software steering rules into firmware command mailboxes, maintaining software lists that mirror promiscuous QPs and steering entries, and exporting attach/detach APIs used by Ethernet, InfiniBand, VF command wrappers, and tunnel offload paths.

## Important APIs and Data Structures

- MGM sizing helpers: `mlx4_get_mgm_entry_size()` and `mlx4_get_qp_per_mgm()`.
- Firmware command wrappers: `mlx4_QP_FLOW_STEERING_ATTACH()`, `mlx4_QP_FLOW_STEERING_DETACH()`, `mlx4_READ_ENTRY()`, `mlx4_WRITE_ENTRY()`, `mlx4_WRITE_PROMISC()`, and `mlx4_GID_HASH()`.
- Legacy table operations: `find_entry()`, `mlx4_qp_attach_common()`, `mlx4_qp_detach_common()`, `mlx4_init_mcg_table()`, and `mlx4_cleanup_mcg_table()`.
- Flow steering operations: `mlx4_flow_attach()`, `mlx4_flow_detach()`, `mlx4_tunnel_steer_add()`, `mlx4_trans_to_dmfs_attach()`, `mlx4_FLOW_STEERING_IB_UC_QP_RANGE()`, `mlx4_map_sw_to_hw_steering_mode()`, `mlx4_map_sw_to_hw_steering_id()`, and `mlx4_hw_rule_sz()`.
- Public attach APIs: `mlx4_multicast_attach()`, `mlx4_multicast_detach()`, `mlx4_unicast_attach()`, `mlx4_unicast_detach()`, and promiscuous add/remove APIs for unicast and multicast.
- Promiscuous software state: `struct mlx4_steer`, `struct mlx4_promisc_qp`, and `struct mlx4_steer_index`, stored under `mlx4_priv(dev)->steer`.
- Firmware table format: `struct mlx4_mgm` with `gid`, `members_count`, `next_gid_index`, and `qp[]`, plus `MGM_QPN_MASK` and `MGM_BLCK_LB_BIT` from `mlx4.h`.

## Control Flow

DMFS flow attach starts at `mlx4_flow_attach()`. It allocates a command mailbox, verifies that the target QP exists, writes a hardware control block with `trans_rule_ctrl_to_hw()`, serializes each `struct mlx4_spec_list` through `parse_trans_rule()`, and sends `MLX4_QP_FLOW_STEERING_ATTACH`. Detach passes the registration ID to `MLX4_QP_FLOW_STEERING_DETACH`. `mlx4_tunnel_steer_add()` builds a VXLAN-oriented rule of outer Ethernet, VXLAN, and inner Ethernet specs.

Legacy multicast/unicast attach starts at `mlx4_qp_attach_common()`. It locks `mcg_table.mutex`, hashes the GID with `find_entry()`, reuses an empty MGM slot or allocates an AMGM bitmap entry, checks capacity and duplicate QPNs, adds the QP, writes the MGM, links an AMGM into the hash chain if needed, and then updates Ethernet promiscuous tracking via `new_steering_entry()` or `existing_steering_entry()`.

Legacy detach uses `mlx4_qp_detach_common()`. It finds the entry, handles promiscuous duplicate rules, removes the QPN by swapping with the last member, writes the updated MGM when members remain, or removes the MGM/AMGM from the chain and frees AMGM bitmap state when it becomes empty. Detach suppresses errors when the persistent device state is already in internal error during closing.

Promiscuous add/remove flows use `add_promisc_qp()` and `remove_promisc_qp()`. Adding records the QPN in the per-port/per-steer promiscuous list, injects it into every existing steering entry unless restricted for mfunc unicast, and writes the default promiscuous firmware entry. Removal deletes from the default entry and all steering entries, respecting duplicate tracking.

Public attach functions dispatch by steering mode. In A0, Ethernet multicast attach/detach can be a no-op. In B0, Ethernet GIDs are tagged with the steering selector and either wrapped through `mlx4_QP_ATTACH()` for mfunc devices or handled by the legacy MGM path. In `MLX4_STEERING_MODE_DEVICE_MANAGED`, attaches are translated to DMFS rules and detaches use registration IDs.

## Dependencies

The file depends on Linux list, export, string, and Ethernet address helpers. It uses mlx4 command APIs and QP lookup from the mlx4 core interfaces and relies on `mlx4.h` for `struct mlx4_priv`, MCG/steering data structures, command prototypes, bitmap APIs, and constants.

Within the listed subset, `main.c` initializes and clears `priv->steer` and calls `mlx4_init_mcg_table()`/`mlx4_cleanup_mcg_table()`. `mlx4.h` defines `struct mlx4_mgm`, `struct mlx4_mcg_table`, `struct mlx4_steer`, `struct mlx4_promisc_qp`, and exported prototypes. `mlx4_en.h` clients can indirectly use this file through multicast, flow steering, VXLAN tunnel steering, and promiscuous APIs.

## Integration Points

- Firmware command interface: MCG read/write/hash commands, QP attach commands, PROMISC wrapped commands, and QP flow steering attach/detach.
- Ethernet receive mode: promiscuous and all-multicast mode use `mlx4_multicast_promisc_*()`, `mlx4_unicast_promisc_*()`, or DMFS promiscuous registrations.
- Multicast membership: Ethernet and IB QPs attach to GID/MAC-derived groups through `mlx4_multicast_attach()` and `mlx4_unicast_attach()`.
- SR-IOV/mfunc: VF requests are mediated through wrapped commands such as `mlx4_QP_ATTACH()` and `mlx4_PROMISC_wrapper()`, and unicast promiscuous is explicitly disallowed in mfunc mode.
- Tunnel offload: `mlx4_tunnel_steer_add()` creates VXLAN-capable steering rules when the core selected tunnel offload support.

## Risks

- The legacy MGM/AMGM table is capacity-bound by `num_qp_per_mgm` and AMGM bitmap entries. Full groups return `-ENOMEM`, which can look like memory pressure even when it is a firmware table limit.
- Promiscuous duplicate handling is subtle. A QP that is both explicitly attached and promiscuous must not be removed from hardware until the non-promiscuous membership state allows it.
- `find_entry()` walks firmware hash chains and treats a zero-member AMGM as corruption. Bad firmware state or missed software bookkeeping can cause detach failures.
- Several flows mutate the caller-provided GID for Ethernet steering by setting bits in `gid[7]`; callers must not assume the buffer remains unchanged.
- DMFS parser support is selective: IPv6 returns `-EOPNOTSUPP`, and rule-size/id tables must match firmware expectations exactly.
- In mfunc mode, some operations are wrapped and permissioned differently than native PF paths; wrong mode detection can bypass local state or reject valid requests.

## Test/Build Signals

- Build should cover exports from `mcg.c` used by both Ethernet and IB consumers and ensure structures from `mlx4.h` match mailbox serialization sizes.
- Legacy steering tests should attach/detach multiple QPs to the same multicast GID, fill an MGM to capacity, allocate AMGM chain entries, and remove head and non-head entries.
- Promiscuous tests should add/remove unicast and multicast promiscuous QPs before and after explicit steering entries exist, including duplicate QPN cases.
- DMFS tests should attach/detach Ethernet, IB, IPv4, TCP/UDP, and VXLAN rules, verify registration IDs, and confirm IPv6 rejection.
- Error-path signals include logged "MGM is full", "MGID not found", "QP not found", "DMFS is not enabled", and internal-error detach success behavior.

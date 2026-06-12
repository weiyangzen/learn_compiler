# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/resource_tracker.c

## Purpose

This file implements the mlx4 master-side resource tracker used in multifunction/SR-IOV mode. It records which slave owns each firmware resource, enforces per-slave quotas, validates slave command parameters before forwarding commands to firmware, and tears down all resources owned by a slave during cleanup or function reset.

The tracked resources include QPs, CQs, SRQs, MPTs, MTTs, EQs, MACs, VLANs, counters, XRC domains, and flow-steering rules. The file also adjusts virtualized parameters such as port numbers, GID/P_Key indexes, sched queues, VLAN behavior, RoCE source MAC selection, and flow steering rule ownership.

## Important APIs and Data Structures

- `struct res_common`: common node embedded in most tracked resources. It carries the rb-tree key `res_id`, owner slave, current state, saved transition states, list membership, and a `removing` flag.
- Resource-specific records: `struct res_qp`, `res_mtt`, `res_mpt`, `res_eq`, `res_cq`, `res_srq`, `res_counter`, `res_xrcdn`, `res_fs_rule`, plus list-only `mac_res`, `vlan_res`, and `res_gid`.
- State enums: `res_qp_states`, `res_mtt_states`, `res_mpt_states`, `res_eq_states`, `res_cq_states`, `res_srq_states`, `res_counter_states`, `res_xrcdn_states`, and `res_fs_rule_states`.
- Tracker primitives: `res_tracker_lookup()`, `res_tracker_insert()`, `add_res_range()`, `rem_res_range()`, `get_res()`, `put_res()`, `find_res()`, state transition helpers such as `qp_res_start_move_to()` and `res_end_move()`.
- Quota APIs: `mlx4_init_resource_tracker()`, `mlx4_free_resource_tracker()`, `mlx4_init_quotas()`, `mlx4_grant_resource()`, `mlx4_release_resource()`, and `mlx4_calc_vf_counters()`.
- Virtual command wrappers: `mlx4_ALLOC_RES_wrapper()`, `mlx4_FREE_RES_wrapper()`, `mlx4_SW2HW_MPT_wrapper()`, `mlx4_RST2INIT_QP_wrapper()`, `mlx4_SW2HW_CQ_wrapper()`, `mlx4_SW2HW_SRQ_wrapper()`, `mlx4_QP_ATTACH_wrapper()`, `mlx4_QP_FLOW_STEERING_ATTACH_wrapper()`, and matching query, modify, detach, and reset wrappers.
- Cleanup entry points: `mlx4_delete_all_resources_for_slave()`, `mlx4_bond_fs_rules()`, `mlx4_unbond_fs_rules()`, and `mlx4_vf_immed_vlan_work_handler()`.

## Control Flow

Initialization allocates a `slave_list` array, initializes per-slave per-resource lists, initializes one rb-tree per resource type, and builds per-resource quota/accounting arrays. For common object classes, quotas are derived from device capabilities and reserved firmware ranges. MAC/VLAN accounting is per port, while most other classes are global per function.

Allocation commands enter through `mlx4_ALLOC_RES_wrapper()`. The low byte of `vhcr->in_modifier` selects the resource type, and helpers reserve firmware resources, grant quota, create tracker entries, and return firmware IDs in `vhcr->out_param`. Free commands enter through `mlx4_FREE_RES_wrapper()` and reverse this process only if state and reference checks pass.

Hardware-ownership transitions are wrapped command by command. For example, MPT, QP, EQ, CQ, and SRQ SW2HW paths first mark the tracker object busy, validate that referenced MTT/CQ/SRQ objects belong to the same slave, call `mlx4_DMA_wrapper()` or `mlx4_cmd()`, increment referenced object counts, and then finalize the state. HW2SW or reset paths call firmware, drop references, and move the resource back to an allocated or mapped state.

QP transition wrappers perform extra virtualization. They convert slave-visible port/sched-queue fields, update P_Key and GID indexes, verify VF rate-limit and GID bounds, reject unauthorized MLX proxy QP creation, validate RoCE source MAC ownership, adjust tunneled QKeys, and update vport/VLAN state before allowing firmware ownership transitions.

Flow steering attach validates or injects L2 headers so a VF can only steer traffic for assigned MACs. Device-managed steering rules are tracked as `RES_FS_RULE`; bonded mode can mirror rules to the peer port and unwind them on unbond or detach.

Slave cleanup uses `mlx4_delete_all_resources_for_slave()` to reset RoCE GIDs, lock the slave tracker, remove VLANs/MACs/flow rules, then unwind QPs, SRQs, CQs, MPTs, EQs, MTTs, counters, and XRC domains. Each cleanup helper first attempts to move all resources of that type to busy state, then walks the saved previous state down through firmware and software teardown steps.

## Dependencies

This file depends on Linux kernel rb-trees, lists, spinlocks, mutexes, atomics, workqueues, Ethernet helpers, and mlx4 core headers. It calls lower-level allocation and command helpers such as `__mlx4_qp_reserve_range()`, `__mlx4_cq_alloc_icm()`, `__mlx4_srq_alloc_icm()`, `__mlx4_mpt_alloc_icm()`, `__mlx4_alloc_mtt_range()`, `__mlx4_register_mac()`, `__mlx4_register_vlan()`, `mlx4_cmd()`, `mlx4_cmd_imm()`, and `mlx4_DMA_wrapper()`.

It also integrates with steering helpers, RoCE/GID helpers, vport state, bonding state, mlx4 statistics counters, and the master/slave state stored under `mlx4_priv(dev)->mfunc.master`.

## Integration Points

The file is central to the mlx4 multifunction command virtualization path. Slave commands are mediated by the wrappers here before firmware sees them. Resource references maintained here protect shared objects from being freed while QPs, CQs, SRQs, EQs, MPTs, or flow rules still depend on them.

`mlx4_init_resource_tracker()` and `mlx4_free_resource_tracker()` are lifecycle hooks for master initialization and teardown. `mlx4_delete_all_resources_for_slave()` is the reset/remove hook for one slave. `mlx4_calc_vf_counters()` feeds VF-visible counter aggregation. Bonding callbacks use `mlx4_bond_fs_rules()` and `mlx4_unbond_fs_rules()` to mirror or remove flow-steering rules.

## Risks

The file mixes quota accounting, resource graph references, firmware ownership state, and virtualization policy. A small missed reference increment/decrement can either leak resources or allow a still-referenced MTT/CQ/SRQ to be freed. State transitions rely on `from_state`, `to_state`, busy state, and `removing`; error paths must abort transitions in exactly the right order.

Several wrappers directly rewrite mailbox fields supplied by a VF. Mistakes in endianness, port conversion, mailbox offsets, or validation can expose PF resources, allow unauthorized steering, or break guest networking. Cleanup paths intentionally continue after firmware command failures, which is pragmatic for reset but can leave hardware/software state skewed. There is also a suspicious typo-like condition in `remove_eq_ok()` checking MPT states rather than EQ states, which is worth treating carefully during any change.

## Test and Build Signals

This file is compiled as part of the mlx4 Ethernet/RDMA driver, not the mlx5 core Makefile listed in this work item. Useful build signals are full kernel builds with mlx4 multifunction/SR-IOV support enabled and compiler warnings for pointer arithmetic, endian conversions, and locking annotations.

Runtime signals require SR-IOV or multifunction mlx4 coverage: VF resource allocation/free, QP/CQ/SRQ/MR lifecycle, VF reset cleanup, MAC/VLAN registration, RoCE QP setup, flow steering attach/detach, and bonding/unbonding with device-managed steering. Negative tests should exercise quota exhaustion, invalid port conversion, unauthorized MAC/GID use, and cleanup while resources are busy.

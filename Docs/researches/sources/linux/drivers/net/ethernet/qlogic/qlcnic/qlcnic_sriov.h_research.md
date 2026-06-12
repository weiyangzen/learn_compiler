# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov.h

## Purpose
This header defines the shared SR-IOV contract for the qlcnic 83xx driver paths. It describes the PF/VF back-channel packet format, transaction tracking, VF state, per-VF vport policy, resource limits, VLAN mode, and the public functions that connect common VF logic with PF-only enforcement.

## Important APIs and Data Structures
- `struct qlcnic_bc_hdr` and `struct qlcnic_bc_payload` define a fragmented 1024-byte back-channel message format, with endian-specific bitfield layout for version, command/response type, op type, fragment numbering, command opcode, and sequence id.
- `enum qlcnic_bc_commands` defines private back-channel commands: channel init, channel terminate, ACL query, and guest VLAN configuration.
- `struct qlcnic_bc_trans` tracks one transaction, including headers, payloads, current fragments, sequence id, response completion, state, and the target `struct qlcnic_vf_info`.
- `struct qlcnic_vf_info` owns per-VF state: PCI function id, RX/TX context ids, guest VLAN list, work items, active/pending transaction queues, command lock, vport pointer, and VLAN list lock.
- `struct qlcnic_back_channel` owns the workqueues and async command list used to deliver VF/PF traffic.
- `struct qlcnic_sriov` is the adapter-level SR-IOV object, with vport handle, VF count, allowed VLAN policy, max resources, back-channel state, and VF array.
- Function prototypes expose common initialization/cleanup, VF register map and ops setup, back-channel event handling, VLAN helpers, PF SR-IOV configuration, FLR handling, and netdev VF controls.

## Control Flow
The header does not implement flow itself, but its types define the state machine used by the implementation: `QLC_INIT`, `QLC_WAIT_FOR_CHANNEL_FREE`, `QLC_WAIT_FOR_RESP`, `QLC_ABORT`, and `QLC_END`. VF state bits gate sending, receiving, channel ownership, loaded-channel state, hardware FLR, and software FLR. When `CONFIG_QLCNIC_SRIOV` is disabled, PF-specific hooks compile to no-op or harmless stub functions, allowing shared code to build without PF SR-IOV support.

## Dependencies
The header includes Linux type and PCI definitions plus `qlcnic.h`, so it depends on core qlcnic adapter, mailbox, netdev, and hardware-context types. It also exposes `qlcnic_83xx_reg_tbl` and `qlcnic_83xx_ext_reg_tbl` for VF register-map setup.

## Integration Points
The public prototypes are used by VF initialization, PF SR-IOV enable/disable, mailbox command rewriting, netdev VF administration, and interrupt/event paths. `qlcnic_sriov_enable_check()` is the central inline predicate for code that must avoid SR-IOV work unless `__QLCNIC_SRIOV_ENABLE` is set.

## Risks
`struct qlcnic_bc_hdr` uses C bitfields with explicit endian branches; any mismatch with firmware layout will corrupt back-channel command parsing. The header exposes shared mutable state without hiding locking rules, so callers must respect the locks embedded in `struct qlcnic_trans_list`, `struct qlcnic_vf_info`, and `struct qlcnic_back_channel`. Stubbed PF functions under non-SR-IOV builds can hide behavior differences if call sites assume real PF side effects.

## Test and Build Signals
The strongest build signal is successful compilation with and without `CONFIG_QLCNIC_SRIOV`. Runtime validation comes from channel init/term back-channel commands, VF mailbox request/response completion, PF FLR work execution, and netdev operations such as setting VF MAC, VLAN, rates, and spoof-check state.

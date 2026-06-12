# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_dev.c

## Purpose

This file orchestrates HiNIC hardware-device bring-up, teardown, management callbacks, IO activation, resource state, interrupt configuration, and board/capability queries. It is the top-level glue between PCI/HWIF setup, AEQs, management/mailbox channels, devlink fault reporting, and IO queue creation.

## Important APIs/Data Structures

- Public lifecycle APIs are `hinic_init_hwdev`, `hinic_free_hwdev`, `hinic_hwdev_ifup`, and `hinic_hwdev_ifdown`.
- Query/access APIs include `hinic_hwdev_num_qps`, `hinic_hwdev_get_sq`, `hinic_hwdev_get_rq`, `hinic_get_board_info`, and MSI-X/CI helpers.
- `struct hinic_pfhwdev` extends `struct hinic_hwdev` with PF-to-management state, NIC callbacks, and common self-message handlers.
- `struct hinic_cap` is filled from firmware capabilities and controls queue counts and VF limits.
- Fault and watchdog handlers report firmware/hardware fatal events through devlink health reporters.

## Control Flow

- `hinic_init_hwdev` allocates and initializes `hinic_hwif`, enables MSI-X, waits for outbound state, initializes AEQs, initializes PF/VF management and mailbox channels, resets L2NIC resources, reads capabilities, initializes VF resources, initializes firmware context, and marks resources active.
- `init_pfhwdev` initializes management and mailbox channels, registers L2NIC and COMM management handlers for PF/PPF, registers VF mailbox callbacks for VF, sets PF action active, and registers devlink.
- `hinic_hwdev_ifup` gets the global base QPN, initializes CEQs/CMDQs/WQs via `hinic_io_init`, creates QPs, waits or reenables doorbells, and sets HW IO context.
- `hinic_hwdev_ifdown` clears IO resources through management firmware, destroys QPs, and frees IO state.
- `hinic_free_hwdev` reverses activation: marks resources clean, frees VF and PFHW state, frees AEQs, disables MSI-X, and unmaps HWIF.

## Dependencies

- Uses `hinic_hw_if.c` for BAR mapping, function attributes, PF action, doorbell/outbound state, and MSI-X register helpers.
- Uses `hinic_hw_eqs.c` for AEQ lifecycle and management event delivery.
- Uses `hinic_hw_mgmt.c` and `hinic_hw_mbox.c` for firmware and VF/PF messaging.
- Uses `hinic_hw_io.c` and `hinic_hw_qp.c` for CEQs, CMDQs, WQs, and QPs.
- Uses devlink health helpers through included devlink-specific declarations.

## Integration Points

- Main driver code receives `struct hinic_hwdev *` from `hinic_init_hwdev` and later calls `ifup/ifdown` as the network device opens or closes.
- Port and HILINK helpers wrap `hinic_msg_to_mgmt` for L2NIC/HILINK command modules.
- NIC event callbacks registered with `hinic_hwdev_cb_register` are invoked from management L2NIC events.
- Queue consumers access SQ/RQ pointers through `hinic_hwdev_get_sq` and `hinic_hwdev_get_rq`.

## Risks

- Bring-up has many ordered dependencies; management/mailbox cannot work before AEQs, and IO cannot work before CEQs/CMDQs and doorbell mapping.
- Error unwinding spans devm allocations, explicit IRQ/MSI-X resources, workqueues, and firmware state changes.
- Capability parsing clamps queue counts; incorrect counts can misalign MSI-X entry slicing for CEQ/SQ/RQ.
- Callback unregister waits for running callbacks, so dead callbacks or stuck handlers can delay teardown.
- Resource state and IO clear commands depend on firmware responses and status fields, not just transport success.

## Test/Build Signals

- Build signal: the file should resolve all cross-layer APIs from HWIF, EQ, management, mailbox, IO, QP, SR-IOV, and devlink headers.
- Bring-up signal: `hinic_init_hwdev` reaches `HINIC_RES_ACTIVE` after FW context initialization.
- IO signal: `hinic_hwdev_ifup` creates CEQs, CMDQs, QPs, and writes HW IO context without firmware status errors.
- Fault signal: malformed fault/watchdog event sizes are rejected, while valid events can reach devlink health reporters.

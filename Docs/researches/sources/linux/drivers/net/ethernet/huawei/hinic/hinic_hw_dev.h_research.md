# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_dev.h

## Purpose

This header defines the top-level HiNIC hardware-device model, firmware command ids, management payload structures, capability records, fault records, and exported hardware-device APIs used by the NIC driver.

## Important APIs/Data Structures

- `struct hinic_hwdev` contains the HWIF pointer, MSI-X table, AEQs, function-to-IO channel, mailbox channel, NIC capabilities, port id, and devlink private pointer.
- `struct hinic_pfhwdev` embeds `struct hinic_hwdev` and adds PF-to-management state plus callback dispatch tables.
- Firmware payload structs include `hinic_cmd_fw_ctxt`, `hinic_cmd_hw_ioctxt`, `hinic_cmd_clear_io_res`, `hinic_cmd_set_res_state`, `hinic_cmd_hw_ci`, `hinic_msix_config`, and board/fault/watchdog records.
- Command enums cover L2NIC port commands, HILINK commands, ucode commands, management event commands, callback states, and resource states.
- Exported declarations cover hardware lifecycle, IO up/down, callbacks, port/HILINK messaging, queue access, MSI-X control, CI programming, and board info.

## Control Flow

- Device initialization fills `struct hinic_hwdev`, registers management/mailbox callbacks, gets `struct hinic_dev_cap`, and stores parsed results in `struct hinic_cap`.
- IO setup writes `struct hinic_cmd_hw_ioctxt`, resource state changes use `struct hinic_cmd_set_res_state`, and queue CI programming uses `struct hinic_cmd_hw_ci`.
- Management events index `struct hinic_nic_cb` by command offset from `HINIC_MGMT_MSG_CMD_BASE`.
- Fault and watchdog management messages are decoded into the fault/watchdog structs defined here before devlink reporting.

## Dependencies

- Includes PCI, type, bitops, and devlink declarations.
- Depends on HINIC HWIF, EQ, management, QP, IO, and mailbox headers.
- The command constants are consumed by management, mailbox validation, device setup, IO setup, and port-control code.

## Integration Points

- `hinic_hw_dev.c` is the primary implementation of the APIs and structures declared here.
- `hinic_hw_io.c` uses `hinic_cmd_hw_ioctxt` and `hinic_cmd_hw_ci` to program queue state through management.
- `hinic_hw_mbox.c` validates VF-submitted common commands using command structs and limits defined here.
- Higher-level network and port code uses port command enums and exported messaging helpers.

## Risks

- Command numeric values are firmware ABI and must not be renumbered casually.
- Several payloads rely on exact field order, sizes, status bytes, and reserved padding.
- Callback state bits are used for wait-on-unregister behavior; incorrect state transitions can race with asynchronous management events.
- Queue and VF capability fields gate resource allocation sizes and MSI-X slicing.

## Test/Build Signals

- Build signal: firmware payload structs must match all users in device, IO, mailbox, and management sources.
- Runtime signal: management commands should return expected `status` and `out_size` values for the payload structures declared here.
- Integration signal: queue accessors and IO setup can use `struct hinic_hwdev` without circular type issues because this header aggregates the hardware layers.

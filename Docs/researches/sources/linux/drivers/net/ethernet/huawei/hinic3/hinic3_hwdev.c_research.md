# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hwdev.c

## Purpose
Builds and tears down the core HINIC3 hardware device. It coordinates HWIF setup, configuration management, AEQ/CEQ, mailbox, PF-to-management channel, common attributes, CMDQs, periodic time sync, capability discovery, feature publication, and API-stop behavior.

## Important APIs/Data Structures
Exports `hinic3_init_hwdev()`, `hinic3_free_hwdev()`, and `hinic3_set_api_stop()`. Internal init state bits track management, mailbox, and CMDQ channel initialization. It uses `struct hinic3_hwdev` as the root object, `struct msix_entry` arrays for AEQ/CEQ allocation, and `DEFINE_IDA()` for auxiliary device IDs.

## Control Flow
`hinic3_init_hwdev()` allocates `hwdev`, initializes HWIF, marks chip present, creates the hardware workqueue, initializes config management, initializes communication channels, queries capabilities, starts PPF time-sync work, and writes negotiated common features back to firmware. Communication channel setup initializes AEQs and mailbox first, optionally PF management buffers, resets and negotiates common attributes, initializes CEQs, sets WQ page size, and initializes CMDQs. Free reverses features, PPF work, RX/TX flush, comm channels, config management, workqueue, HWIF, IDA, and memory.

## Dependencies
Depends on CSR bitfields, EQ/CEQ APIs, mailbox and management layers, command queue helpers, common firmware commands, HWIF register access, Linux workqueues, IDA, and spinlocks.

## Integration Points
`hinic3_lld.c` calls this after PCI BAR mapping and before auxiliary NIC attachment. `hinic3_main.c` later receives `hwdev` through the auxiliary device. AEQ callbacks registered here route mailbox and firmware events into `hinic3_mbox.c` and `hinic3_mgmt.c`.

## Risks
Initialization has many ordered dependencies: mailbox requires AEQs, management commands require mailbox, CMDQs require CEQs, and capability discovery requires common channels. `hinic3_set_api_stop()` must wake or time out in-flight mailbox/CMDQ operations when the chip disappears. Partial init failures must unwind exactly once.

## Test/Build Signals
Probe success exercises nearly every path. Failure-injection around IRQ allocation, mailbox init, CMDQ init, and firmware command failures would validate unwinds. Shutdown/remove tests should verify no delayed work or in-flight API waits survive teardown.

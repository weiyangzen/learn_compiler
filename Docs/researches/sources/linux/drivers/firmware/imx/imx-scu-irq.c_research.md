# Research: sources/linux/drivers/firmware/imx/imx-scu-irq.c

## Purpose
Implements i.MX SCU general interrupt handling and notification over the legacy SCU mailbox RPC interface.

## Important APIs/data structures
Exports notifier registration helpers, `imx_scu_irq_get_status()`, `imx_scu_irq_group_enable()`, and `imx_scu_enable_general_irq_channel()`. Tracks wakeup status in `scu_irq_wakeup[IMX_SC_IRQ_NUM_GROUP]`.

## Control flow
General IRQ mailbox callback schedules work. The worker loops through SCU IRQ groups, reads status via RPC, records wakeup source data, calls `pm_system_wakeup()`, and notifies subscribers. Setup requests the `gip3` mailbox channel and creates `/sys/firmware/scu_wakeup_source/wakeup_src`.

## Dependencies
Uses SCU IPC handle, mailbox, blocking notifiers, workqueues, firmware resource IDs, sysfs/kobjects, and PM wakeup.

## Integration points
Part of `CONFIG_IMX_SCU`. Clients register notifier blocks to receive SCU interrupt status by group.

## Risks
`imx_scu_irq_group_enable()` indexes `scu_irq_wakeup[group]` without a local group range check. Wakeup sysfs output can be empty if no source was recorded.

## Test/build signals
Runtime tests should enable groups, inject SCU IRQs, verify notifier calls, and read `/sys/firmware/scu_wakeup_source/wakeup_src`.

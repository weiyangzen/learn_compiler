# Research: sources/linux/drivers/usb/chipidea/core.c

## Purpose
`core.c` is the main ChipIdea HDRC core driver. It maps registers, detects capabilities and revision, initializes PHY/ULPI, configures platform policy, registers host/gadget/OTG roles, dispatches IRQs, manages role switch/extcon events, exposes role sysfs, and implements system/runtime PM.

## Important APIs/Data Structures
Exported APIs are `ci_hdrc_add_device`, `ci_hdrc_remove_device`, `ci_hdrc_query_available_role`, `hw_phymode_configure`, `hw_read_intr_enable`, `hw_read_intr_status`, `hw_device_reset`, `hw_port_test_set`, `hw_port_test_get`, and `ci_platform_configure`. Internal data centers on `struct ci_hdrc`, `struct hw_bank`, role drivers, extcon cable state, and `struct ci_hdrc_platform_data`.

## Control Flow
Platform glue calls `ci_hdrc_add_device`, which normalizes platform data, allocates a child platform device, attaches resources/data, and registers it. `ci_hdrc_probe` maps hardware, initializes ULPI/PHY, detects OTG capability, registers host/gadget role drivers based on `dr_mode`, initializes OTG/FSM if needed, registers USB role switch when requested, chooses and starts an initial role unless in FSM mode, requests IRQ, registers extcon notifiers, enables runtime PM, starts FSM, and creates debugfs files. IRQ handling first deals with low-power wakeups, then OTG/FSM ID/VBUS events, then delegates to the current role's IRQ callback.

## Dependencies
It depends on platform devices, DMA/IO, extcon, role switch, PHY and USB PHY frameworks, regulators, runtime PM, pinctrl, OF helpers, EHCI/gadget role code, OTG/FSM code, ULPI, and debugfs helpers.

## Integration Points
All ChipIdea glue drivers instantiate this core. Host and gadget implementations register role drivers consumed here. OTG code owns workqueue-driven role changes. Platform data callbacks customize LPM, notifications, hub control, burst settings, and PHY behavior.

## Risks
Probe has many partial-initialization paths; unwind ordering must match role, PHY, ULPI, and role-switch lifetimes. Role switching is split across IRQ, workqueue, sysfs, extcon, and USB role switch entry points, so serialization via `ci->mutex`, `ci->lock`, and IRQ disabling is critical. PM resume checks power loss by a shared address-list register and queues recovery work.

## Test/Build Signals
Build should cover host-only, gadget-only, OTG, FSM, and glue-driver combinations. Runtime signals include successful child probe, role sysfs read/write, extcon and USB role switch changes, host/gadget enumeration, debugfs file creation, and suspend/resume including wakeup interrupt and power-loss recovery.

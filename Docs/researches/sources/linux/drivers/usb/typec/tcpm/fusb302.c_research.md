# Research: sources/linux/drivers/usb/typec/tcpm/fusb302.c

## Purpose
This file implements the Fairchild/OnSemi FUSB302 Type-C Port Controller driver for TCPM. It provides TCPC callbacks for CC control, VBUS/VCONN, PD transmit/receive, toggling, and interrupt-driven state changes over I2C.

## Important APIs/Data Structures
- `struct fusb302_chip` holds I2C state, TCPM port/device callbacks, VBUS regulator, optional extcon charger detection, IRQ/work state, CC/PD state, and debugfs log buffers.
- `init_tcpc_dev()` populates the `struct tcpc_dev` callback table used by `tcpm_register_port()`.
- `tcpm_set_cc()`, `tcpm_get_cc()`, `tcpm_start_toggling()`, `tcpm_set_vconn()`, `tcpm_set_vbus()`, `tcpm_set_pd_rx()`, `tcpm_set_roles()`, and `tcpm_pd_transmit()` implement the TCPC contract.
- `fusb302_irq_work()` reads interrupt/status registers and calls TCPM notifications such as `tcpm_cc_change()`, `tcpm_vbus_change()`, `tcpm_pd_receive()`, `tcpm_pd_hard_reset()`, and `tcpm_pd_transmit_complete()`.
- `fusb302_pd_send_message()` and `fusb302_pd_read_message()` encode/decode PD messages through the FUSB302 FIFO token format.

## Control Flow
Probe validates I2C block capability, allocates state, obtains optional extcon and required VBUS regulator, creates a workqueue, initializes work items and TCPC callbacks, obtains IRQ GPIO or client IRQ, creates/gets a connector fwnode, registers a DisplayPort HPD bridge, registers the TCPM port, then requests the interrupt. The hard IRQ disables the level IRQ and schedules work; work reads and handles FUSB302 interrupt registers, then re-enables the IRQ. Delayed BC-level work debounces current advertisement changes. Remove frees IRQs, cancels work, unregisters TCPM, releases fwnode, destroys workqueue, and removes debugfs.

## Dependencies
The driver depends on I2C SMBus block transfers, GPIO descriptors, regulators, extcon, debugfs, TCPM, Type-C, PD helpers, workqueues, and optional DRM DP HPD bridge support.

## Integration Points
It is a TCPM controller provider and exposes its connector through firmware or a software node fallback with default source/sink PDOs. It may consume legacy charger information through extcon and controls external VBUS through a regulator. PD and CC state changes are fully delegated to TCPM through callback notifications.

## Risks
The file as present contains apparent compile-breaking defects, including truncated/duplicated regions in debugfs setup, a duplicated `init_gpio()` declaration, and visible malformed output around `tcpm_set_vbus()` in the source snapshot. Runtime risks include lock ordering between IRQ work and delayed work, level IRQ re-enable after error paths, and correct interpretation of FUSB302 comparator thresholds for source/sink detection. The fallback software fwnode provides minimal PDOs and may not match board power capabilities.

## Test/Build Signals
Build should compile with TCPM, I2C, regulator, extcon, debugfs, and DRM bridge configurations and catch the apparent source defects. Runtime tests should exercise attach as source and sink, DRP toggling, VBUS/VCONN regulator control, PD message TX/RX, hard reset handling, suspend/resume IRQ deferral, and debugfs log readability.

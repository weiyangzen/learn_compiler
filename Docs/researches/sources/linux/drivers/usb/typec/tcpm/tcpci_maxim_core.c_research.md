# Research: sources/linux/drivers/usb/typec/tcpm/tcpci_maxim_core.c

## Purpose

This file implements the I2C driver glue for Maxim TCPCI-compatible USB Type-C Port Controllers, with device-specific handling layered around the generic TCPCI/TCPM core. It initializes Maxim registers, registers a TCPCI port, handles alerts in a threaded IRQ path, controls source VBUS through a regulator, forwards USB Power Delivery events to TCPM, supports Fast Role Swap recovery, controls a vendor USB switch register, and integrates contaminant-detection behavior supplied by the Maxim support header.

The driver deliberately overrides generic TCPCI initialization by returning an error from its `init` callback after it has programmed the chip itself. This preserves the device-specific alert masks, extended-status masks, power-control setup, and vendor handling that generic TCPCI setup would otherwise overwrite.

## Important APIs and Data Structures

- `struct max_tcpci_chip`: the central per-device object, defined by `tcpci_maxim.h` and used here for the I2C client, `struct tcpci_data`, `struct tcpci`, `struct tcpm_port`, regulator handle, contaminant state, and VCONN-swap veto state.
- `struct tcpci_data`: populated with Maxim-specific callbacks and feature flags before `tcpci_register_port()`.
- `max_tcpci_regmap_config`: 8-bit register and value regmap configuration with writes limited to `0x00..0x95`.
- Register helpers such as `max_tcpci_read8()`, `max_tcpci_read16()`, `max_tcpci_write8()`, and `max_tcpci_write16()` are used throughout and come from the local Maxim header.
- TCPM/TCPCI integration APIs include `tcpci_register_port()`, `tcpci_unregister_port()`, `tcpci_get_tcpm_port()`, `tcpm_pd_receive()`, `tcpm_pd_transmit_complete()`, `tcpm_cc_change()`, `tcpm_vbus_change()`, `tcpm_sourcing_vbus()`, `tcpm_pd_hard_reset()`, `tcpm_sink_frs()`, `tcpm_port_error_recovery()`, `tcpm_port_clean()`, and `tcpm_port_is_toggling()`.
- Power APIs include `devm_regulator_get_exclusive()`, `regulator_is_enabled()`, `regulator_enable()`, and `regulator_disable()`.

## Control Flow

Probe allocates `struct max_tcpci_chip`, initializes an I2C regmap, reads `TCPC_POWER_STATUS` as a basic device-access check, fills `tcpci_data`, calls `max_tcpci_init_regs()`, registers the TCPCI port, stores the TCPM port pointer, requests a threaded IRQ with a small top half, and enables wakeup. Managed cleanup unregisters the TCPCI port through `devm_add_action_or_reset()`.

`max_tcpci_init_regs()` clears standard, vendor, and extended alerts; enables VSAFE0V detection; enables VCONN over-current fault reporting; programs the alert mask for transmit, receive, hard reset, power, CC, extended, disconnect, overflow, and fault events; clears `TCPC_POWER_CTRL`; and unmasks sink Fast Role Swap in the extended alert mask.

The interrupt top half `max_tcpci_isr()` records a PD wakeup event and wakes the thread if the TCPM port exists. The threaded handler `max_tcpci_irq()` repeatedly reads `TCPC_ALERT` and delegates each nonzero snapshot to `_max_tcpci_irq()` until alerts are drained.

`_max_tcpci_irq()` clears all handled alerts except receive status before RX data is retrieved, handles standalone RX overflow, clears and interprets fault status, handles extended FRS alerts, checks VSAFE0V extended status, dispatches RX messages through `process_rx()`, forwards VBUS and CC changes to TCPM, reinitializes after hard reset, and reports transmit completion through `process_tx()`.

`process_rx()` reads the count and frame type from the hidden receive buffer, validates SOP/SOP-prime frame types and bounded message length, reads the complete receive buffer, copies the PD header and payload into `struct pd_message`, clears RX status and optional overflow, then calls `tcpm_pd_receive()`.

`max_tcpci_set_vbus()` lazily obtains the exclusive `vbus` regulator, rejects simultaneous source and sink requests, enables the regulator for source mode, disables it otherwise, and tolerates missing regulators for sink-only changes. `max_tcpci_frs_sourcing_vbus()` uses this same path so software regains explicit source control after autonomous FRS boost behavior.

## Dependencies

This file depends on Linux I2C, IRQ, regmap, regulator, module, and USB Type-C/PD/TCPM/TCPCI interfaces. It also depends on `tcpci_maxim.h` for the Maxim chip structure, register helpers, contaminant detection API, and contaminant state definitions.

Runtime dependencies include a reachable I2C device, an IRQ line, an optional or required `vbus` regulator depending on source operation, and a device-tree match such as `maxim,max33359` or an I2C ID of `maxtcpc`.

## Integration Points

The main integration point is `tcpci_register_port()`, where the driver provides TCPCI callbacks and capability flags:

- `set_vbus` for regulator-backed source VBUS.
- `start_drp_toggling` to reinitialize Maxim registers as toggling starts.
- `init` set to a local function that blocks generic TCPCI reinitialization.
- `frs_sourcing_vbus` for Fast Role Swap source recovery.
- `set_partner_usb_comm_capable` for vendor USB switch control.
- `check_contaminant` and `attempt_vconn_swap_discovery` for contaminant-aware behavior.
- `TX_BUF_BYTE_x_hidden`, `auto_discharge_disconnect`, `vbus_vsafe0v`, and `cable_comm_capable` feature flags.

Alerts are integrated with TCPM by translating chip events into TCPM state-machine notifications. Power, CC, hard reset, PD RX, PD TX, FRS, VSAFE0V, and VCONN over-current events all enter TCPM through explicit callbacks.

## Risks

- `process_rx()` casts byte-buffer pointers directly to `u16 *` and `u32 *`, which relies on architectures tolerating the alignment produced by the local stack buffer offsets.
- The custom `tcpci_init()` returns `-1` intentionally to prevent generic setup. This is functional but non-obvious and could be misinterpreted as an initialization failure path by future changes.
- Missing `vbus` regulator is treated as success for sink-only changes but as an error for source operation; board descriptions must match intended source capability.
- IRQ processing returns negative register errors through an `irqreturn_t` path in several cases. That preserves failure information locally but is unusual for interrupt handlers.
- Alert clearing order is delicate, especially around `TCPC_ALERT_RX_STATUS` and overflow; clearing RX status too early would lose messages.
- Hard reset and anomalous `TCPC_POWER_STATUS == 0xff` trigger register reinitialization, so changes to init sequencing can affect recovery behavior.

## Test and Build Signals

Useful build signals are successful compilation of the TCPCI Maxim driver with I2C, regmap, regulator, TCPM, and USB Type-C support enabled, and no unresolved references to the helper functions in `tcpci_maxim.h`.

Runtime validation should cover probe against a matching I2C device, alert-mask programming, IRQ delivery, PD message receive and transmit completion, hard-reset recovery, regulator-backed source VBUS enable/disable, missing-regulator sink-only behavior, Fast Role Swap handling, VSAFE0V/VBUS status notifications, USB switch vendor register writes, and contaminant/VCONN-over-current paths.

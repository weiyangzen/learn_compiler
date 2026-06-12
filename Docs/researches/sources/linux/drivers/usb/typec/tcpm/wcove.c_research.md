# Research: sources/linux/drivers/usb/typec/tcpm/wcove.c

## Purpose
`wcove.c` is the WhiskeyCove PMIC USB Type-C PHY driver for Intel platforms. It is a hardware-specific TCPC implementation that adapts WhiskeyCove register operations and ACPI `_DSM` methods to the generic TCPM policy engine. The driver registers a single TCPM port, reports CC/VBUS/PD interrupt events, and implements the `struct tcpc_dev` callbacks required by `tcpm_register_port()`.

## Important APIs/data structures
The main private object is `struct wcove_typec`. It stores a device lock, `struct device *dev`, PMIC `struct regmap *regmap`, the parsed ACPI DSM GUID, cached VBUS state, an embedded `struct tcpc_dev`, and the returned `struct tcpm_port *tcpm`.

The register definitions cover WhiskeyCove USB-C control, status, IRQ, PD configuration, RX, TX, and FIFO areas. Important groups include:

- `USBC_CONTROL1` for source/sink/DRP mode and advertised source current.
- `USBC_CC1_STATUS` and `USBC_CC2_STATUS` for CC interpretation.
- `USBC_IRQ1` and `USBC_IRQ2` for thermal/short, CC change, RX, reset, and TX completion events.
- `USBC_PDCFG2` and `USBC_PDCFG3` for enabling SOP reception and configuring roles/revision.
- `USBC_RXSTATUS`, `USBC_RXINFO`, and `USBC_RX_DATA` for inbound PD packets.
- `USBC_TXCMD`, `USBC_TXINFO`, and `USBC_TX_DATA` for outbound PD packets.

The ACPI DSM function IDs are represented by `enum wcove_typec_func`: drive VBUS, orientation, role, and drive VCONN. `wcove_typec_func()` wraps `acpi_evaluate_dsm()` for these side-band hardware operations.

The TCPC callbacks implemented here are `wcove_init`, `wcove_get_vbus`, `wcove_set_vbus`, `wcove_set_vconn`, `wcove_get_cc`, `wcove_set_cc`, `wcove_set_polarity`, `wcove_set_current_limit`, `wcove_set_roles`, `wcove_set_pd_rx`, `wcove_pd_transmit`, and `wcove_start_toggling`.

## Control flow
Probe starts in `wcove_typec_probe()`. It obtains the parent PMIC regmap, platform IRQ, parses the DSM GUID, verifies required DSM functions with `acpi_check_dsm()`, fills the embedded `tcpc_dev` callback table, creates a software fwnode with local Type-C/PD properties, registers the port through `tcpm_register_port()`, and installs `wcove_typec_irq()` as a threaded IRQ handler.

Initialization through `wcove_init()` writes `USBC_CONTROL1` to zero and unmasks both WhiskeyCove USB-C IRQ banks. The generic TCPM engine then drives the rest of attach, detach, and PD negotiation through this driver's TCPC callbacks.

CC state is read in `wcove_get_cc()` by reading both CC status registers and mapping hardware bits through `wcove_to_typec_cc()`. CC control is set in `wcove_set_cc()` by selecting sink mode, source mode with default/1.5A/3A current, or open state in `USBC_CONTROL1`. DRP toggling is started by `wcove_start_toggling()` using DRP mode plus a random toggle setting.

PD transmit flow is handled by `wcove_pd_transmit()`. It checks that the TX buffer is ready, copies the PD header and payload bytes into the TX data register window, maps the TCPM transmit type to a WhiskeyCove command, programs maximum retries, and starts transmission. Completion is later reported from IRQ handling through `tcpm_pd_transmit_complete()`.

Interrupt flow is centralized in `wcove_typec_irq()`. It locks the driver, reads both IRQ status registers and VBUS status, handles VCONN over-temperature and short events by disabling VCONN via DSM, reports VBUS changes with `tcpm_vbus_change()`, reports CC changes with `tcpm_cc_change()`, drains all RX PD packets with `wcove_read_rx_buffer()` and `tcpm_pd_receive()`, reports hard reset with `tcpm_pd_hard_reset()`, reports TX success or failure, then writes back IRQ bits to clear them and clears the PMIC charger interrupt latch.

Remove flow masks both IRQ banks, unregisters the TCPM port, and removes the software fwnode.

## Dependencies
The driver depends on ACPI for DSM calls, platform-device binding, the Intel SoC PMIC MFD parent for its regmap, IRQ support, and the generic TCPM API from `linux/usb/tcpm.h`.

Its firmware capabilities are not read from ACPI properties directly. Instead, it creates a software node with fixed properties: dual data role, dual power role, try sink preference, one 5V/1.5A source PDO, two sink PDOs, and a 15 W operating sink power. Those properties are consumed by `tcpm_register_port()` in `tcpm.c`.

Hardware operations are split between regmap register writes and ACPI DSM functions. VBUS drive, VCONN drive, orientation, and host/device role selection are DSM-backed; CC mode, PD RX enable, PD TX, and status reads are register-backed.

## Integration points
The primary integration point is `struct tcpc_dev`: this file implements the low-level controller operations and delegates policy decisions to TCPM. TCPM calls this driver for CC advertisement, VBUS/VCONN control, role configuration, polarity, PD RX enable, and PD transmit.

The reverse integration is interrupt-driven: WhiskeyCove hardware events are converted into TCPM callbacks. RX packet data is passed as `struct pd_message` with SOP type `TCPC_TX_SOP`. TX completion is translated to `TCPC_TX_SUCCESS` or `TCPC_TX_FAILED`.

The platform integration is through the `bxt_wcove_usbc` platform driver and `MODULE_ALIAS("platform:bxt_wcove_usbc")`. The driver expects the parent device to provide `struct intel_soc_pmic` with a valid PMIC regmap.

## Risks
The register and DSM split is a maintenance risk. If a platform firmware DSM implementation has different semantics from the register programming, TCPM can believe a role, orientation, VBUS, or VCONN change succeeded when the hardware did something else.

`wcove_read_rx_buffer()` contains a FIXME noting that RX byte count is not checked against the PD header. Malformed or unexpected RX lengths could produce invalid PD messages for TCPM.

The IRQ handler reports RX packets only as SOP and has a REVISIT for cable reset handling. That limits SOP prime or cable-reset behavior compared with controllers that support full PD packet type reporting.

`wcove_set_current_limit()` is a stub returning success. TCPM may call it during sink current updates, but the driver does not enforce or communicate current limits to this hardware.

The fixed software-node PDOs are board-specific and described as safe for the Joule board. Reusing this driver on a different WhiskeyCove platform without revisiting those properties could advertise incorrect capabilities.

## Test/build signals
Build signals include successful compilation with Intel PMIC MFD, ACPI, platform driver, regmap, and TCPM headers available. The driver should link against exported TCPM symbols including `tcpm_register_port`, `tcpm_unregister_port`, `tcpm_pd_receive`, `tcpm_pd_hard_reset`, and `tcpm_pd_transmit_complete`.

Runtime signals include successful DSM availability check, successful software fwnode creation, TCPM port registration, unmasked IRQs after init, CC changes reaching TCPM, VBUS changes causing attach/detach progress, RX PD packets reaching `tcpm_pd_receive()`, and TX completion interrupts unblocking TCPM transmissions. Removal should mask IRQs and unregister without leaving the software node installed.


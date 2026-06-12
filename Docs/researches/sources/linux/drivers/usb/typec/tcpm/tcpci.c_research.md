# Research: sources/linux/drivers/usb/typec/tcpm/tcpci.c

## Purpose
This file implements the generic USB Type-C Port Controller Interface driver and helper library for TCPM. It maps TCPCI registers and alerts to `struct tcpc_dev` callbacks and provides I2C probe/remove support for generic TCPCI controllers.

## Important APIs/Data Structures
- `struct tcpci` stores device, TCPM port, regmap, alert mask, VBUS-control flag, TCPC callback table, vendor data, and optional orientation GPIO.
- `struct tcpci_chip` wraps a generic I2C instance and `struct tcpci_data`.
- `tcpci_register_port()` and `tcpci_unregister_port()` are exported for vendor TCPCI drivers to reuse the generic callback implementation.
- `tcpci_irq()` is exported so vendor drivers can route their IRQs into the generic alert handler.
- TCPC callbacks include CC control, polarity/orientation, VCONN, VBUS, PD RX/TX, FRS, BIST, auto-discharge, contaminant check, and cable communication capabilities.

## Control Flow
Generic I2C probe enables optional VDD, initializes regmap, disables alerts, determines orientation-output support or optional orientation GPIO, registers the TCPM port through `tcpci_register_port()`, requests the IRQ, and enables the computed alert mask. TCPM callbacks read/write TCPCI registers or delegate vendor operations through `struct tcpci_data`. `tcpci_irq()` reads alert status, clears handled alerts, reports CC/VBUS/reset/RX/hard-reset/TX events to TCPM, and loops while more enabled alerts remain. Suspend/resume either configures IRQ wake or masks/unmasks alerts.

## Dependencies
The driver depends on I2C, regmap, GPIO descriptors, regulators, TCPM, Type-C, TCPCI public register definitions, PD helpers, and optional vendor-provided `struct tcpci_data` hooks.

## Integration Points
It is both a standalone I2C driver for compatible generic TCPCI chips and a library for vendor drivers such as Maxim or Richtek TCPCI variants. It registers with TCPM via `tcpm_register_port()` and expects a `connector` child fwnode for port capabilities.

## Risks
The file as present contains apparent compile-breaking defects: duplicated `int ret;` in `tcpci_set_polarity()` and duplicated `if (!tcpci->tcpc.fwnode) {` in `tcpci_parse_config()`. Runtime risks include direct regmap raw endian handling, correct alert clearing order for RX status, threshold math for auto VBUS discharge, and vendor hook return semantics in `set_vbus`. `controls_vbus` is hardcoded true with an `XXX` comment, which may be wrong for some controllers.

## Test/Build Signals
Build should compile both standalone and exported-symbol use cases and catch the apparent source defects. Runtime tests should cover generic probe with connector fwnode, IRQ alert processing for CC/VBUS/RX/TX/hard reset, vendor hook integration, orientation GPIO fallback, FRS/autodischarge threshold programming, and suspend/resume alert masking.

# Research: sources/linux/include/linux/usb/tcpci.h

## Purpose
Defines USB Type-C Port Controller Interface register constants and the Linux TCPCI wrapper API used to connect TCPCI chips to TCPM.

## Important APIs/Data Structures
Register macros define TCPC ID/revision, alert masks, role control, power control/status, fault status, commands, message header info, RX/TX buffers, transmit control, VBUS voltage and alarm registers, and standard output orientation. `struct tcpci_data` supplies regmap, feature flags, and chip-specific callbacks for init, VCONN, DRP toggling, VBUS, FRS, partner USB communication, contaminant checks, and VCONN-swap discovery. APIs include `tcpci_register_port`, `tcpci_unregister_port`, `tcpci_irq`, and `tcpci_get_tcpm_port`. `tcpci_to_typec_cc` maps TCPCI CC encodings to Type-C CC status.

## Control Flow
A TCPCI chip driver fills `tcpci_data`, registers the port, services hardware IRQs by calling `tcpci_irq`, and lets the TCPCI core translate register events into TCPM callbacks. TCPM sends commands through the TCPCI operations and receives CC/VBUS/PD TX/RX/fault events from register alerts.

## Dependencies
Depends on regmap in the provider, Type-C definitions, TCPM types, and bitfield helpers.

## Integration Points
Integrates standard TCPC register-map chips with the generic TCPM policy engine, Type-C role/orientation handling, PD message transport, and optional chip-specific features.

## Risks
Register constants are hardware ABI. Some chips hide TX buffer bytes behind write-count behavior, requiring `TX_BUF_BYTE_x_hidden`. Alert handling must clear and process bits in the right order. Optional feature flags must match actual chip capabilities.

## Test/Build Signals
Signals include TCPCI chip probe, register ID reads, CC attach/detach interrupts, VBUS status changes, PD RX/TX success/failure alerts, hard reset handling, FRS, VSAFE0V detection, and orientation output writes.

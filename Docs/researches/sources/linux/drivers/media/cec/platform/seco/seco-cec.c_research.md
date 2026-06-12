# Research: sources/linux/drivers/media/cec/platform/seco/seco-cec.c

## Purpose
This file implements the SECO x86 board CEC driver backed by an embedded controller accessed through an SMBus-like I/O port protocol. It also optionally exposes IR receive support.

## Important APIs/Data Structures
`struct secocec_data` holds the platform device, CEC adapter, notifier, optional RC device, IRQ, and device pointer. `smb_word_op` is the core 16-bit command transport, wrapped by `smb_wr16` and `smb_rd16`. CEC adapter callbacks are `secocec_adap_enable`, `secocec_adap_log_addr`, and `secocec_adap_transmit`. Optional IR paths use `rc_dev` and RC5 scancodes.

## Control Flow
Probe locates the HDMI device using DMI/Pci device matching, claims SMBus I/O ports, verifies ACPI/GPIO IRQ setup, checks firmware version, requests a threaded IRQ, allocates/registers the CEC adapter and notifier, and initializes optional IR. Adapter enable clears status and toggles CEC interrupt enable bits. Transmit writes payload length, opcode, packed payload words, then the source/destination byte. IRQ handling reads top-level status, dispatches RX, TX, and IR events, clears status bits, and logs SMBus failures once.

## Dependencies
The driver depends on ACPI, DMI, GPIO descriptors, PCI device lookup, raw I/O port access, CEC core/notifier, optional RC core, platform driver support, and firmware register definitions from `seco-cec.h`.

## Integration Points
It binds ACPI HID `CEC00001`, registers adapter `secocec`, connects to a matched HDMI connector such as UDOO x86 Port B, and optionally provides RC input when `CONFIG_CEC_SECO_RC` is enabled.

## Risks
The SMBus access path uses active polling and raw port I/O, so timeouts, busy locks, or firmware protocol mismatches are central risks. RX packing reads two bytes per register and must avoid writing beyond the CEC message. Firmware below `SECOCEC_LATEST_FW` is rejected.

## Test/Build Signals
Build requires the SECO CEC config and relevant ACPI/GPIO/CEC dependencies. Runtime signals include successful port-region claim, firmware version acceptance, IRQ delivery on GPIO, `cec-ctl` TX/RX behavior, and optional RC5 key events.

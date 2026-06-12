# Research: sources/linux/drivers/media/cec/platform/cros-ec/cros-ec-cec.c

## Purpose
This file implements CEC support through the ChromeOS Embedded Controller. It creates one CEC adapter per EC CEC port, forwards transmit/logical-address/enable commands to EC host commands, and consumes EC MKBP CEC events.

## Important APIs/Data Structures
`struct cros_ec_cec` stores the EC device, event notifier, write command version, port count, and per-port pointers. `struct cros_ec_cec_port` stores the port number, adapter, notifier, receive buffer, and parent pointer. Adapter ops are `cros_ec_cec_adap_enable`, `cros_ec_cec_set_log_addr`, and `cros_ec_cec_transmit`.

## Control Flow
Probe locates the HDMI DRM device and connector names through DMI/PCI matching, queries EC port count, determines the supported write command version, initializes each port with a CEC adapter and notifier, and registers for EC events. Event handling distinguishes old single-port message events from newer port-specific event bitmasks; send OK/failure events complete transmit attempts, and data-ready events trigger `EC_CMD_CEC_READ_MSG` followed by `cec_received_msg()`. Remove unregisters the EC notifier and all adapters.

## Dependencies
The driver depends on the ChromeOS EC protocol and event notifier, platform devices, optional PCI/DMI lookup for connector mapping, CEC core, CEC notifier, and power-management wakeup hooks.

## Integration Points
It bridges EC firmware CEC support into the Linux CEC framework. Notifier registration binds each EC port to a DRM connector name. Suspend/resume enables or disables wake on the EC IRQ when the device may wake the system.

## Risks
DMI connector tables must match EC port order and hardware routing; missing entries cause probe failure or no notifier configuration. Old EC firmware supports only one port and command version zero, so multi-port handling must reject incompatible firmware. Firmware performs retries, so failed sends are reported with `CEC_TX_STATUS_MAX_RETRIES` to avoid extra core retries. Event handling depends on EC event-size and event-type correctness.

## Test/Build Signals
Signals include successful `CEC_CROS_EC` builds, probe on DMI-supported systems, one `/dev/cec*` per EC port, correct connector info, transmit completion from EC events, receive delivery from both old and new firmware event paths, and wakeup behavior across suspend/resume.

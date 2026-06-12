# Research: sources/linux/drivers/iio/proximity/cros_ec_mkbp_proximity.c

## Purpose
This platform IIO driver exposes a ChromeOS EC MKBP switch bit as a proximity sensor. It supports direct raw reads and threshold events on proximity state changes.

## Important APIs/Data Structures
`struct cros_ec_mkbp_proximity_data` stores the EC device, IIO device, mutex, notifier, last proximity state, and event enable flag. The single proximity channel exposes raw data and an either-direction threshold event with enable control.

## Control Flow
Probe allocates IIO state, initializes `last_proximity` to unknown, registers the IIO device, and registers a notifier on the EC event chain. Direct reads send `EC_CMD_MKBP_INFO` requesting current switch state, validate response size, parse `EC_MKBP_FRONT_PROXIMITY`, and return 0/1. Notifier callbacks process MKBP switch events, compare state with the previous value, and push rising or falling IIO threshold events when enabled. Resume queries current state and pushes an event if it changed while suspended.

## Dependencies
The driver depends on the ChromeOS EC protocol and notifier infrastructure, platform devices, IIO events/sysfs, mutexes, unaligned little-endian helpers, and PM sleep ops.

## Integration Points
It binds to OF compatible `google,cros-ec-mkbp-proximity` as a child of a ChromeOS EC device. It uses the parent EC's `event_notifier`, `event_data`, `last_event_time`, and command transport.

## Risks
Event direction is inverted relative to state naming: a true proximity state maps to `IIO_EV_DIR_FALLING`, false maps to `IIO_EV_DIR_RISING`. Notifier registration is not devm-managed, so remove must unregister reliably. Clock selection affects whether EC event time or current IIO time is used.

## Test/Build Signals
Build with `CROS_EC` and IIO events enabled. Runtime tests should cover raw query success and wrong-size `-EPROTO`, event enable toggling, notifier-driven state transitions, resume state reconciliation, and remove unregister behavior.


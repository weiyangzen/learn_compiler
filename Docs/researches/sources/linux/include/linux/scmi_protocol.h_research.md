# Research: sources/linux/include/linux/scmi_protocol.h

## Purpose
This header defines the in-kernel client interface for the ARM SCMI protocol stack. It exposes common SCMI metadata, protocol-specific operation tables, device/driver registration helpers, and notification report formats so client drivers can consume firmware-provided clocks, performance domains, power domains, sensors, resets, voltage domains, power capping zones, and pin control resources.

## Important APIs/Data Structures
Key data structures include `struct scmi_revision_info`, `struct scmi_clock_info`, `struct scmi_perf_domain_info`, `struct scmi_sensor_info`, `struct scmi_voltage_info`, and `struct scmi_powercap_info`. Each protocol has a matching operations table, such as `scmi_clk_proto_ops`, `scmi_perf_proto_ops`, `scmi_power_proto_ops`, `scmi_sensor_proto_ops`, `scmi_reset_proto_ops`, `scmi_voltage_proto_ops`, `scmi_powercap_proto_ops`, and `scmi_pinctrl_proto_ops`. `struct scmi_handle` is the main client entry point for acquiring protocol operation sets and registering notifications. `struct scmi_device`, `struct scmi_device_id`, and `struct scmi_driver` integrate SCMI clients with the Linux driver model.

## Control Flow
Client drivers bind through `scmi_driver_register()` or the `module_scmi_driver()` helper. During probe, a client uses the device's `scmi_handle` to acquire protocol-specific operations with `devm_protocol_get()` or `devm_protocol_acquire()`. Calls then flow through the selected protocol operation table into the SCMI core transport. Notification users register `notifier_block` callbacks through `scmi_notify_ops`, and callbacks receive event IDs plus one of the protocol-specific report structures.

## Dependencies
The header depends on core kernel types and helpers from `linux/bitfield.h`, `linux/device.h`, `linux/notifier.h`, and `linux/types.h`. It is conditionally active around `CONFIG_ARM_SCMI_PROTOCOL`, returning `-EINVAL` for driver registration when the SCMI stack is not reachable.

## Integration Points
The interface connects firmware transports to clock, power, reset, regulator/voltage, hwmon/IIO-style sensor, thermal, powercap, pinctrl, and PM clients. `enum scmi_std_protocol` gives the canonical protocol IDs used to request protocol handles. The notification report structures are consumed by client subsystems that react to platform events.

## Risks
Many fields encode firmware capabilities and bit-packed SCMI specification values; incorrect interpretation can produce wrong units, invalid ranges, or unsupported commands. Callers must honor `__must_check` return values and feature flags such as asynchronous support, forbidden controls, and notification availability. Atomic transport detection matters because some clients may call into SCMI from contexts that cannot sleep.

## Test/Build Signals
Build coverage comes from `CONFIG_ARM_SCMI_PROTOCOL` and client drivers using `module_scmi_driver()`. Compile errors usually indicate mismatched operation-table signatures or missing configuration dependencies. Runtime signals include successful client probe, protocol acquisition failures, notifier registration results, and firmware-reported capability mismatches.

# Research: sources/linux/drivers/input/rmi4/rmi_f01.c

## Purpose

This file implements the RMI4 Function 01 handler, the core device-control function present on RMI devices. It reads product/manufacturer/device properties, exposes identifying sysfs attributes, controls sleep/configured/report-rate/charger/no-sleep bits, handles reset and attention status, and supports suspend/resume behavior.

## Important APIs/Data Structures

- `struct f01_basic_properties` stores manufacturer ID, product properties/info, date code, tester/serial data, product ID, firmware ID, package ID, and capability booleans.
- `struct f01_device_control` stores control register state such as sleep mode, no-sleep, charger input, report rate, and configured bit.
- `struct f01_data` stores query/control/command base addresses, cached properties/control bytes, and platform policy.
- `rmi_f01_read_properties()` reads query registers and decodes optional fields.
- `rmi_f01_get_product_ID()` exposes the product ID to the RMI core.
- `rmi_f01_handler` supplies probe, remove, config, suspend, resume, and attention callbacks to the RMI bus.

## Control Flow

- Probe allocates `f01_data`, reads basic properties from the query base, parses OF/platform overrides, reads control registers, creates sysfs attributes, and stores the function data.
- Sysfs show callbacks expose manufacturer ID, date of manufacture, product ID, firmware ID, and package ID from cached query data.
- Config writes device-control bits to mark the device configured and apply report-rate/no-sleep/charger policy.
- Suspend updates sleep mode and no-sleep bits according to configured power policy; resume restores normal operation and control state.
- Attention reads the F01 data/status register, checks reset/unconfigured/bootloader/status bits, and requests reset or configuration processing by the physical driver when needed.
- Remove deletes the sysfs group and frees F01 private data.

## Dependencies

- Depends on RMI bus/function types, RMI physical-driver helpers, Linux device/sysfs APIs, OF properties, and transport register reads/writes.
- Function 01 is registered through the static handler list in `rmi_bus.c` and included unconditionally in `rmi_core.o` by the RMI4 Makefile.
- Uses constants from `rmi_driver.h` for product ID access and core integration.

## Integration Points

- Provides foundational identity and control services for the physical RMI driver and other function handlers.
- Sysfs attributes expose device identification to userspace under the F01 function device.
- Attention/reset/config callbacks coordinate with `rmi_driver.c` reset and config processing.
- `rmi_f01_get_product_ID()` lets the core name or describe the whole RMI input device.

## Risks

- Query layout is capability-dependent; reading optional fields at wrong offsets corrupts cached identity data.
- Device-control bits combine sleep, charger, report-rate, no-sleep, and configured state; careless writes can put the sensor to sleep or leave it unconfigured.
- Attention status must distinguish reset, bootloader, and ordinary status codes to avoid endless reset/config loops.
- Sysfs exposes cached values, so failed probe reads can present incomplete or misleading identification if not handled.

## Test/Build Signals

- Build signal: F01 links into `rmi_core.o` and `rmi_f01_handler` is registered by the RMI bus.
- Probe signal: F01 sysfs attributes appear and product/manufacturer/firmware/package fields read successfully.
- Runtime signal: sensor transitions to configured normal operation, attention callbacks trigger reset/config handling when status bits change, and suspend/resume update sleep state correctly.
- Failure signal: unconfigured or bootloader status in F01 attention prevents full normal input operation until reset/config paths succeed.

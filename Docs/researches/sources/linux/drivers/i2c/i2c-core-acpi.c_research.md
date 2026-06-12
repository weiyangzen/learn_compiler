# Research: sources/linux/drivers/i2c/i2c-core-acpi.c

## Purpose
This file provides ACPI support for the Linux I2C core. It parses ACPI I2cSerialBus resources, enumerates ACPI-described I2C clients, resolves IRQs and bus speeds, handles ACPI hotplug notifications, creates clients from selected resources, and optionally implements ACPI GenericSerialBus operation regions over I2C.

## Important APIs and Data Structures
Key structures include `struct i2c_acpi_lookup`, `struct i2c_acpi_irq_context`, `struct i2c_acpi_handler_data`, and packed `struct gsb_buffer`. Exported APIs include `i2c_acpi_get_i2c_resource()`, `i2c_acpi_client_count()`, `i2c_acpi_find_bus_speed()`, `i2c_acpi_find_adapter_by_handle()`, `i2c_acpi_new_device_by_fwnode()`, and `i2c_acpi_waive_d0_probe()`. When `CONFIG_ACPI_I2C_OPREGION` is enabled, it also provides install/remove space-handler helpers.

## Control Flow
Enumeration starts with `i2c_acpi_register_devices()`, which walks the ACPI namespace and calls `i2c_acpi_add_device()` for devices whose I2cSerialBus resource targets the adapter. Lookup fills `i2c_board_info` with address, 10-bit flag, fwnode, type/modalias, and adapter handle. Registration marks ACPI devices enumerated and creates I2C clients unless platform quirks skip enumeration. Bus speed lookup walks all clients for a bus, picks the slowest speed, and applies forced-speed quirks for specific devices. ACPI reconfiguration notifications add or remove I2C clients and adapter bindings as devices appear or disappear.

## Dependencies
The code depends on ACPI core resource APIs, I2C core internals, device/fwnode matching, GPIO/IRQ resource helpers, SMBus helpers, module exports, and optional GenericSerialBus operation-region support.

## Integration Points
I2C adapter registration calls into ACPI enumeration when adapters have ACPI companions. Drivers can call exported helpers for IRQ lookup, speed lookup, adapter lookup, secondary-resource client creation, and D0-probe waiver decisions. The ACPI notifier handles hotplug-style namespace changes.

## Risks
ACPI tables can contain bogus I2C devices, wrong bus speeds, missing adapters, or multiple I2cSerialBus resources. The file has explicit ignore and forced-speed quirk tables, but new firmware issues may still require additions. Operation-region handling creates temporary `i2c_client` objects and maps ACPI access types to SMBus/I2C transfers, so incorrect access length or resource parsing can surface as firmware method failures.

## Test and Build Signals
Build requires ACPI and I2C core support, with extra coverage under `CONFIG_ACPI_I2C_OPREGION`. Runtime validation should include client enumeration, IRQ and GPIO IRQ fallback lookup, forced-speed quirks, hot-add/hot-remove notifications, secondary-resource client creation, D0 probe waiver behavior, and operation-region read/write paths for byte, word, block, and multibyte access.

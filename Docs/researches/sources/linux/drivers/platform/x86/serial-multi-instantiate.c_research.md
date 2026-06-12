# Research: sources/linux/drivers/platform/x86/serial-multi-instantiate.c

## Purpose
This pseudo driver instantiates multiple I2C or SPI client devices from one ACPI fwnode when firmware groups several serial-bus resources under a single ACPI device. It exists to make non-standard ACPI descriptions usable by normal child drivers.

## Important APIs/Data Structures
`struct smi_node` describes the bus type and an array of `struct smi_instance` entries. Each instance names the client modalias/type and IRQ source flags. `struct smi` tracks allocated I2C and SPI child devices for cleanup. IRQ flags select none, GPIO IRQ, APIC/platform IRQ, auto-detect, and optional IRQ behavior.

## Control Flow
`smi_probe()` reads match data and dispatches to I2C, SPI, or auto-detect. I2C probing counts ACPI I2C resources, allocates client storage, creates `i2c_board_info` per instance, resolves IRQs, and calls `i2c_acpi_new_device()`. SPI probing counts ACPI SPI resources, allocates SPI devices with `acpi_spi_device_alloc()`, sets modalias/init name/IRQ, and calls `spi_add_device()`. Remove unregisters all instantiated children.

## Dependencies
The file depends on ACPI serial-bus helpers, I2C, SPI, platform IRQ handling, GPIO IRQ extraction, managed allocations, and ACPI match data.

## Integration Points
ACPI IDs map to sensor, USB-C controller, audio amplifier, and dummy-device instance lists. A source comment notes that new IDs must also be added to ACPI scan ignore logic so this pseudo driver, rather than default enumeration, owns instantiation.

## Risks
The instance array must match ACPI resource count; too few real entries produces `-ENODEV` and unregisters everything. Auto-detect preserves historical behavior by preferring I2C if any I2C resources exist, even if SPI resources are also present. Dummy devices are used to consume alias/non-real resources.

## Test/Build Signals
Build requires ACPI plus reachable I2C and/or SPI support. Runtime signals include probe logs stating how many I2C/SPI devices were instantiated, child devices binding to their real drivers, and clean unregister on platform-driver removal.

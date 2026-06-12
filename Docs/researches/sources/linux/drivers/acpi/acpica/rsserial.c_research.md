# Research: sources/linux/drivers/acpi/acpica/rsserial.c

## Purpose
`rsserial.c` defines conversion tables for the newer variable-length resource families: GPIO, clock input, pin function/config/group/group-function/group-config, and serial-bus descriptors for I2C, SPI, UART, and CSI2.

## Important APIs/Data Structures
- `acpi_rs_convert_gpio`, `acpi_rs_convert_clock_input`, `acpi_rs_convert_pin_function`, `acpi_rs_convert_pin_config`, `acpi_rs_convert_pin_group`, `acpi_rs_convert_pin_group_function`, `acpi_rs_convert_pin_group_config`.
- Serial-bus subtype tables: `acpi_rs_convert_i2c_serial_bus`, `acpi_rs_convert_spi_serial_bus`, `acpi_rs_convert_uart_serial_bus`, `acpi_rs_convert_csi2_serial_bus`.
- Uses specialized conversion opcodes for variable tails: `ACPI_RSC_COUNT_GPIO_PIN`, `ACPI_RSC_MOVE_GPIO_PIN`, `ACPI_RSC_COUNT_GPIO_RES`, `ACPI_RSC_MOVE_GPIO_RES`, `ACPI_RSC_COUNT_SERIAL_VEN`, `ACPI_RSC_MOVE_SERIAL_VEN`, `ACPI_RSC_COUNT_SERIAL_RES`, and `ACPI_RSC_MOVE_SERIAL_RES`.
- Works with resource-source strings, label strings, vendor-data pointers, pin tables, and subtype-specific serial-bus flag fields.

## Control Flow
- The file is declarative; `rsmisc.c` executes the tables.
- GPIO and pin-family descriptors first copy fixed header and flag fields, then compute pin-table length from AML offsets, attach internal pointers to decoded pin arrays, then decode resource-source/label strings and vendor data into the trailing aligned storage.
- Common serial-bus descriptors copy shared metadata first, then split into subtype-specific fields such as I2C access mode, SPI wire/clock fields, UART framing fields, or CSI2 PHY/local-port information.
- Serial-bus tables use minimum type-data constants to separate fixed subtype payload from optional vendor data and optional resource-source strings.

## Dependencies
- Executed by `rsmisc.c` and registered through serial-bus and normal dispatch tables in `rsinfo.c`.
- Size calculations for all variable tails must match `rscalc.c`.
- Dump metadata for the same layouts is in `rsdumpinfo.c`.

## Integration Points
- `rslist.c` selects these tables for AML serial-bus descriptors and internal serial-bus resource types.
- Public APIs in `rsxface.c` expose decoded GPIO/serial resources retrieved from `_CRS`, `_PRS`, and `_AEI`.
- `rsdump.c` uses the resulting internal layouts for debug display.

## Risks
- These are the most offset-heavy and variable-length resource families in the subset; mismatched offsets or count math can corrupt pointer placement.
- The file intentionally reuses GPIO helper opcodes for multiple pin-related descriptors, which reduces duplication but tightens coupling to shared offset semantics.
- Serial-bus subtype minimum-length constants must remain synchronized with AML structure definitions and sizing logic.

## Test/Build Signals
- Built unconditionally as part of `ACPI_RESOURCES`.
- No local tests appear; meaningful coverage would need round-trip cases for each subtype, especially descriptors with nonempty pin tables, labels, vendor blobs, and resource-source strings.

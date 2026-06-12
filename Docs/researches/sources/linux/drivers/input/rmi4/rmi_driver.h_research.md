# Research: sources/linux/drivers/input/rmi4/rmi_driver.h

## Purpose

This header defines internal RMI4 physical-driver constants, Page Description Table structures, register descriptor structures, physical-driver APIs, and optional function helper declarations.

## Important APIs/Data Structures

- Constants define Synaptics input naming/vendor ID, PDT locations, BSR location, PDT entry size, PDT scan range, and end-of-PDT detection.
- `struct pdt_entry` stores query, command, control, data, interrupt count, function version, and function number fields read from the PDT.
- `struct rmi_register_desc_item` and `struct rmi_register_descriptor` describe variable register layouts and subpacket presence bitmaps.
- Prototypes expose PDT scanning, function lookup, sensor enable, IRQ enable/disable, interrupt probing, function initialization, and register descriptor helpers.
- Conditional prototypes/stubs cover optional F03 and F34 helper support depending on Kconfig.

## Control Flow

- This header has no executable flow.
- `rmi_driver.c` uses the PDT constants to scan hardware, convert PDT entries into function devices, and parse register descriptors.
- Function handlers can call the declared helpers to query product IDs, manipulate F03 buttons, or create F34 sysfs support when compiled.

## Dependencies

- Depends on `rmi_bus.h` for RMI device/function types and on `<linux/rmi.h>` indirectly through that header.
- Optional helper declarations depend on `CONFIG_RMI4_F03` and `CONFIG_RMI4_F34`.
- Implementations are split across `rmi_driver.c`, `rmi_f01.c`, and optional function files.

## Integration Points

- Shared by the RMI physical driver and function handlers as the internal core contract.
- Connects F01 product metadata, F03 button override helpers, and F34 firmware sysfs support to the broader driver.
- PDT definitions define how transports become function child devices through the RMI bus.

## Risks

- PDT address constants and end markers are hardware-contract values; changes can break discovery across all RMI devices.
- Register descriptor bitmap sizes must match the parser in `rmi_driver.c`; mismatch can corrupt offset calculations.
- Optional stubs must preserve call-site behavior when function support is disabled.

## Test/Build Signals

- Build signal: RMI core and selected function handlers compile with these prototypes and optional stubs.
- Probe signal: PDT entries decode into expected function numbers and base addresses.
- Runtime signal: register descriptor helper results match function driver expectations for variable register maps.

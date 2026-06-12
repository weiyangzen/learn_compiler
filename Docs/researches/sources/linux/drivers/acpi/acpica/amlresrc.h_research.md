# Research: sources/linux/drivers/acpi/acpica/amlresrc.h

## Purpose
`amlresrc.h` defines the packed AML resource-descriptor layouts used to overlay raw resource-template byte streams. It is the binary schema layer beneath ACPICA resource parsing, resource generation, and compiler/disassembler resource support.

## Important APIs/Data Structures
- Resource-tag string macros such as `ACPI_RESTAG_ADDRESS`, `ACPI_RESTAG_LENGTH`, `ACPI_RESTAG_INTERRUPT`, and `ACPI_RESTAG_VENDORDATA` map symbolic ASL resource fields to names used by tools.
- Small-descriptor structs cover IRQ, DMA, IO, fixed IO, fixed DMA, start/end dependent, vendor-small, and end-tag formats.
- Large-descriptor structs cover memory24/32, fixed memory32, address16/32/64, extended address64, extended IRQ, generic register, GPIO, serial bus, pin-function/config/group families, and clock input.
- `struct asl_resource_node` and `struct asl_resource_info` support compiler-side resource-template construction and parse-tree bookkeeping.
- `union aml_resource` overlays every descriptor form plus utility views (`descriptor_type`, `byte_item`, `word_item`, `dword_item`) so callers can interpret a raw AML pointer as the right descriptor.
- Interface prototypes such as `mp_save_gpio_info`, `mp_save_serial_info`, `mp_get_connection_info`, and HID/DDN helpers connect resource parsing with compiler/disassembler namespace analysis.

## Control Flow
- Resource consumers point a byte pointer at AML and cast/overlay it with `union aml_resource` or a specific packed descriptor struct from this header.
- Descriptor parsing proceeds by reading the common small or large header, then branching by `descriptor_type` into a more specific layout.
- Many descriptors contain fixed headers plus optional trailing data like pin lists, vendor bytes, or resource-source strings; the header offsets and lengths guide later walkers/converters.
- Compiler/disassembler helper functions capture semantic device/resource relationships derived from parsed resource descriptors.

## Dependencies
- Uses ACPICA parse objects and namespace nodes in the compiler/disassembler helper prototypes.
- Requires byte packing via `#pragma pack(1)` because the structs overlay on-wire AML directly.
- Depends on ACPICA base types (`u8`, `u16`, `u32`, `u64`) and flexible-array support macros.

## Integration Points
- `acresrc.h` conversion routines use these struct layouts for byte offsets and descriptor construction.
- Disassembler/compiler resource logic uses the ASL resource tags and `mp_*` helper prototypes.
- Debugger resource dumping and AML/resource round-tripping depend on these packed definitions being exact.

## Risks
- Packing and layout correctness are critical; even small structure changes can desynchronize ACPICA from the ACPI binary format.
- Several modern descriptors have optional trailer regions with multiple offsets. Incorrect offset handling is a common parsing and generation risk.
- Vendor-defined and serial-bus variants broaden the descriptor surface and increase compatibility burden.

## Test/Build Signals
- `#pragma pack(1)` is the strongest build signal: binary compatibility is non-negotiable.
- Revision constants like `AML_RESOURCE_GPIO_REVISION`, `AML_RESOURCE_I2C_REVISION`, and newer pin/clock revisions signal spec-version coverage areas that should be exercised.
- The unionized overlay model means conversion and disassembly code are effective validation paths even though the header itself has no executable logic.

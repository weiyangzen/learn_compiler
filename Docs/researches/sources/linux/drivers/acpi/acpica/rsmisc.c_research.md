# Research: sources/linux/drivers/acpi/acpica/rsmisc.c

## Purpose
`rsmisc.c` is the execution engine for ACPICA’s table-driven resource conversion model. It interprets `struct acpi_rsconvert_info` opcodes and performs the actual field moves, flag extraction, count handling, pointer construction, and control-flow exits for both AML-to-resource and resource-to-AML conversion.

## Important APIs/Data Structures
- `acpi_rs_convert_aml_to_resource(...)`: decodes one AML descriptor into one internal resource structure.
- `acpi_rs_convert_resource_to_aml(...)`: encodes one internal resource into AML.
- Uses many `ACPI_RSC_*` opcode families, including flag operations, count operations, raw moves, GPIO/serial variable-payload helpers, bitmask expansion/packing, address handling, optional source handling, and structured early-exit controls.
- Macros like `INIT_RESOURCE_TYPE`, `INIT_RESOURCE_LENGTH`, and `COMPARE_*` unpack the overloaded fields in `struct acpi_rsconvert_info`.

## Control Flow
- Both functions require the first table entry to be an init opcode that also stores table length.
- AML-to-resource path zeroes and seeds the output object, reads AML descriptor length, then iterates opcodes to move fixed fields, synthesize variable tails, allocate embedded pointers into the tail space, decode bitmasks into lists, and round final resource length to native-word alignment unless running in flag-initialization mode.
- Resource-to-AML path zeros the AML descriptor, sets the header, incrementally updates AML length for variable fields, copies resource-source strings and vendor data into trailing space, packs bitmask lists, and uses `EXIT_LE`, `EXIT_NE`, and `EXIT_EQ` opcodes to select compact AML encodings.
- Address and resource-source opcodes delegate common behavior to `rsaddr.c` and `rsutils.c`.

## Dependencies
- Calls helpers from `rsutils.c`: `acpi_rs_move_data`, `acpi_rs_encode_bitmask`, `acpi_rs_decode_bitmask`, `acpi_rs_get_resource_source`, `acpi_rs_set_resource_source`, `acpi_rs_set_resource_length`, and `acpi_rs_set_resource_header`.
- Uses shared address helpers from `rsaddr.c`.
- Consumes conversion tables defined across `rsaddr.c`, `rsio.c`, `rsirq.c`, `rsmemory.c`, and `rsserial.c`.

## Integration Points
- `rslist.c` invokes these routines repeatedly during full template conversion.
- `rscreate.c` and `rsutils.c` depend on them indirectly for every public resource API.
- The disabled validation examples at the end document semantic checks that are not currently active in the conversion path.

## Risks
- This file is the highest-impact failure point in the resource manager; an opcode bug can break many descriptor families at once.
- The use of flexible trailing storage and embedded pointers is efficient but sensitive to exact length calculations from `rscalc.c`.
- Several semantic validations are disabled under `#if 0`, so format conversion can succeed even when some higher-level resource semantics would be questionable.

## Test/Build Signals
- Built as core `ACPI_RESOURCES` logic with tracing and alignment warnings.
- No standalone tests are present; reliable signals are round-trip equivalence, AML validation after serialization, and successful parsing of variable-length GPIO/serial descriptors.

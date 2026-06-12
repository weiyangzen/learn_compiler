# Research: sources/linux/drivers/acpi/acpica/acmacros.h

## Purpose
`acmacros.h` collects ACPICA-wide C macros for low-level data movement, endian handling, rounding, bit operations, descriptor inspection, opcode-table construction, error reporting, and ASL-converter indirection.

## Important APIs/Data Structures
- Pointer/data access macros: `ACPI_GET8/16/32/64`, `ACPI_SET8/16/32/64`, `ACPI_FORMAT_UINT64`.
- Endian and unaligned-move helpers: `ACPI_MOVE_16_TO_32`, `ACPI_MOVE_64_TO_64`, and the big-endian variants.
- Arithmetic/bit helpers: `ACPI_ROUND_UP`, `ACPI_FIND_LAST_BIT_32`, `ACPI_MASK_BITS_ABOVE_64`, `ACPI_REGISTER_INSERT_VALUE`.
- Descriptor/object helpers: `ACPI_GET_DESCRIPTOR_TYPE`, `ACPI_SET_DESCRIPTOR_PTR`.
- Opcode metadata helpers: `ACPI_OP`, `ARGP_LIST*`, `ARGI_LIST*`, `GET_CURRENT_ARG_TYPE`.
- Error and converter wrappers: `ACPI_ERROR_NAMESPACE`, `ASL_CV_CAPTURE_COMMENTS`, and related macros.

## Control Flow
This header contributes compile-time control flow rather than runtime logic. The macros are used to build opcode tables, normalize data movement across architectures, guard optional error reporting, and switch comment-conversion hooks on or off depending on compiler configuration.

## Dependencies
It depends on ACPICA configuration defines, descriptor layouts, and optional build flags such as `ACPI_BIG_ENDIAN`, `ACPI_MISALIGNMENT_NOT_SUPPORTED`, `ACPI_NO_ERROR_MESSAGES`, and `ACPI_ASL_COMPILER`.

## Integration Points
The macros are used throughout ACPICA, especially by parser opcode tables, hardware register manipulation, descriptor casting, and ASL conversion code. This makes the header ubiquitous even though it contains no functions.

## Risks
Macro-heavy code brings side-effect and portability risk. Incorrect assumptions about alignment, bit width, or endianness can become silent corruption. Conditional wrappers also mean the same source can expand to materially different behavior across builds.

## Test/Build Signals
Build portability is the key signal here. Failures often show up only on specific architectures or configurations, especially endian or misalignment-constrained ones. The opcode-table macros are also a compile-time correctness dependency for parser/interpreter metadata generation.

# Research: sources/linux/drivers/acpi/acpica/exresop.c

## Purpose
Validates and converts resolved AML operands into the exact runtime forms required by each opcode. This is the operand-type matrix for the executor and sits between parse-time opcode metadata and actual opcode implementations.

## Important APIs/Data Structures
- `acpi_ex_resolve_operands` is the central exported routine.
- `acpi_ex_check_object_type` performs exact-type validation with a special case for AML constants used as store targets.
- Opcode metadata is read from `acpi_ps_get_opcode_info(opcode)->runtime_args`.
- Argument kinds such as `ARGI_INTEGER`, `ARGI_BUFFER`, `ARGI_STRING`, `ARGI_REFERENCE`, `ARGI_DATAOBJECT`, and `ARGI_BUFFER_OR_STRING` drive the conversion logic.

## Control Flow
The function looks up opcode metadata, rejects unknown/invalid runtime argument encodings, then walks each 5-bit argument descriptor. For each operand it first classifies namespace nodes versus operand objects, validates internal object types and reference classes, and handles cases that should not be immediately resolved, such as references, store targets, and string-or-reference operands. All other operands are resolved to values with `acpi_ex_resolve_to_value`, then checked or converted according to the requested argument kind: integers may be implicitly converted from strings/buffers, buffers from strings/integers, strings from buffers/integers, mixed compute-data forms accept the three scalar/container types, and some modes accept package data or a narrow subset of references. Status returns are intentionally normalized to AML operand/type errors where the conversion helpers would otherwise return generic `AE_TYPE`.

## Dependencies
Uses `accommon.h`, `amlcode.h`, `acparser.h`, `acinterp.h`, and `acnamesp.h`. It depends on opcode metadata from the parser and on the resolver/conversion helpers in the executor.

## Integration Points
Every executor opcode path that expects fully typed operands relies on this module. Its special-casing for store targets, name references, and index references directly shapes how `exstore.c` and the opcode executors see their inputs.

## Risks
This file codifies ACPI implicit conversion rules, so subtle changes can create broad AML compatibility regressions. Target-reference exceptions are especially sensitive: for example, the `Store` path deliberately preserves `Index` references rather than dereferencing them. Because opcode metadata is table-driven, an incorrect runtime-args description elsewhere can make this module return misleading type failures.

## Test/Build Signals
The best signals are the dense error paths and descriptor/reference diagnostics. Useful coverage should combine opcode families that request every major `ARGI_*` class, especially store targets, mixed integer/string/buffer conversions, debug-object references, and invalid namespace or reference descriptors.

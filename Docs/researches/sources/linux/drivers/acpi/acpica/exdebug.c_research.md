# Research: sources/linux/drivers/acpi/acpica/exdebug.c

## Purpose
`exdebug.c` implements support for stores to the AML `Debug` object. It is a diagnostic output helper, not a semantic execution primitive: its job is to render operand objects, namespace nodes, package contents, and references in a readable form when AML debug output is enabled.

## Important APIs and data structures
- `acpi_ex_do_debug_object()`: the only function in the file.
- Uses `union acpi_operand_object`, `struct acpi_namespace_node`, reference subtypes in `reference.class`, and descriptor-type discrimination via `ACPI_GET_DESCRIPTOR_TYPE(...)`.
- Important globals: `acpi_gbl_enable_aml_debug_object`, `acpi_dbg_level`, `acpi_gbl_display_debug_timer`, `acpi_gbl_integer_byte_width`.

## Control flow
The function is compiled only when `ACPI_NO_ERROR_MESSAGES` is not set. At runtime it first checks whether AML debug-object output is enabled globally or through `ACPI_LV_DEBUG_OBJECT`. If not, stores to `Debug` become no-ops.

It special-cases a one-character newline string so AML can emit raw line breaks without a header. Otherwise it emits a standard prefix, optionally including a timer derived from `acpi_os_get_timer()`, and package element indexes when dumping package contents.

The function then validates the descriptor shape:
- `ACPI_DESC_TYPE_OPERAND`: continues with typed rendering,
- `ACPI_DESC_TYPE_NAMED`: prints node type and address directly,
- other descriptor types: ignored.

Typed operand rendering covers:
- integers, respecting the configured integer width,
- buffers with length and a bounded hex dump,
- strings in quotes,
- packages via recursive descent with indentation,
- local references, including table handles, index references, namespace nodes, and referenced buffer/string/package elements.

For references it can recurse back into `acpi_ex_do_debug_object()` to show the attached node object or package element contents. It ends with a raw debug newline.

## Dependencies
- OS printing/timer hooks: `acpi_os_printf()`, `acpi_os_get_timer()`.
- ACPICA utility helpers for type names, reference names, buffer dumps, and object validation.
- Recursive rendering relies on the internal object model and descriptor tagging.

## Integration points
- Triggered by AML `Store(..., Debug)` execution elsewhere in the interpreter.
- Shares table-handle understanding with `exconfig.c` by recognizing `ACPI_REFCLASS_TABLE`.
- Complements the heavier descriptor dumps in `exdump.c`.

## Risks
- Recursive package/reference printing can be verbose and potentially expensive when debug output is enabled.
- The function is deliberately silent unless debug-object output is enabled, so users debugging AML must know the correct global knobs.
- It assumes internal object validity before deeper rendering and explicitly reports invalid operand objects when detected.

## Test/build signals
- Entire file is absent when `ACPI_NO_ERROR_MESSAGES` is defined.
- Runtime signals are visible debug output for integers, strings, buffers, nested packages, table handles, and namespace-backed references when AML stores to `Debug`.

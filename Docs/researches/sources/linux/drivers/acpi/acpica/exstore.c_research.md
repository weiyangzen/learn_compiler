# Research: sources/linux/drivers/acpi/acpica/exstore.c

## Purpose
Implements the top-level AML store engine. It accepts a source object plus a destination reference or namespace node and dispatches the correct assignment semantics for names, locals/args, package or buffer indexes, fields, debug output, and copy-object behavior.

## Important APIs/Data Structures
- `acpi_ex_store` is the main entry point.
- Helper paths are `acpi_ex_store_object_to_index`, `acpi_ex_store_object_to_node`, and the internal `acpi_ex_store_direct_to_node`.
- Reference-class dispatch uses `ref_desc->reference.class` for `REFOF`, `INDEX`, `LOCAL`, `ARG`, and `DEBUG`.
- Namespace writes rely on `acpi_ns_get_type`, `acpi_ns_get_attached_object`, and `acpi_ns_attach_object`.

## Control Flow
`acpi_ex_store` first validates inputs and distinguishes namespace nodes from operand references. Named destinations are routed directly to `acpi_ex_store_object_to_node` with implicit conversion enabled. Operand destinations must be references or AML constants; constants become no-ops. Reference-class dispatch then selects one of four behaviors: storing into a referenced name node, writing through an `Index` reference, updating a method local/argument via dispatcher helpers, or printing to the debug object. `acpi_ex_store_object_to_index` either replaces a package element with a copied object while adjusting refcounts relative to the parent package, or writes a single byte into a string/buffer-backed index target. `acpi_ex_store_object_to_node` validates target type restrictions, resolves the source as needed, then either performs implicit conversion into scalar/string/buffer nodes, writes raw data into field-like nodes, or copies-and-attaches the source object directly for copy-object or other non-converting cases.

## Dependencies
Includes `accommon.h`, `acdispat.h`, `acinterp.h`, `amlcode.h`, and `acnamesp.h`. It depends on lower-level store helpers in `exstoren.c` and `exstorob.c`, namespace attachment services, field IO paths, and method local storage helpers.

## Integration Points
This is the convergence point for many executor opcodes because most AML target writes eventually funnel through it. It also propagates results back into namespace objects and method-state storage, so both interpreter-visible state and namespace-visible state depend on this module.

## Risks
The package-element refcount adjustments are delicate because package elements inherit references from the parent package itself. Target-type restrictions intentionally differ between `Store` and `CopyObject`, so flattening those semantics would be wrong. Single-byte buffer/string index writes follow the ACPI rule that only the low byte of the source matters, which is easy to miss.

## Test/Build Signals
The file has rich `ACPI_DB_EXEC` logging and explicit errors for invalid targets, unknown reference classes, and illegal package assignments. Useful coverage should include store-to-name, store-to-local/arg, store-to-package-element, store-to-buffer-index, field writes, debug-object writes, and copy-object into multiple target types.

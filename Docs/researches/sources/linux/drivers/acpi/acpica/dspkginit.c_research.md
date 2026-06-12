# Research: sources/linux/drivers/acpi/acpica/dspkginit.c

## Purpose
`dspkginit.c` completes ACPICA package-object construction after parsing. It translates AML `Package` and `VarPackage` parse trees into internal `ACPI_TYPE_PACKAGE` objects, handles firmware/package length mismatches, and resolves deferred named references inside package elements, especially for module-level code where forward references must survive the initial load.

## Important APIs And Data Structures
- `acpi_ds_build_internal_package_obj()` is the main constructor for package operand objects from parse ops.
- `acpi_ds_init_package_element()` is the callback-style element finalizer used both directly and from package-tree walkers.
- `acpi_ds_resolve_package_element()` resolves `ACPI_TYPE_LOCAL_REFERENCE` entries to namespace nodes or data values.
- `union acpi_operand_object` package fields are central: `package.elements`, `package.count`, `package.flags`, `package.aml_start`, `package.aml_length`, and `package.node`.
- `struct acpi_walk_state` contributes parse flags, current AML pointer, and interpreter result stacks used while building elements.
- Namespace/value helpers such as `acpi_ns_lookup()`, `acpi_ex_resolve_node_to_value()`, `acpi_ds_build_internal_object()`, and reference-count helpers drive object conversion and lifetime.

## Control Flow
`acpi_ds_build_internal_package_obj()` first determines whether execution is module-level and locates the non-package parent op so the package can inherit the right namespace node. It creates the package object if needed, allocates a null-terminated element array sized from `NumElements`, and walks the initializer list to build each element.

For ordinary execution, each built element is immediately normalized through `acpi_ds_init_package_element()`. For module-level execution, element resolution is deferred by recording AML position and leaving `AOPOBJ_DATA_VALID` clear so later passes can resolve forward references safely.

The constructor also handles malformed firmware defensively: if the AML initializer list is longer than `NumElements`, it truncates extra elements and drops their references; if shorter, it leaves trailing null entries as ACPI-spec padding. It contains a special failure path for unsupported expression results embedded directly inside package elements.

`acpi_ds_init_package_element()` only acts on references and nested packages. Reference elements flow into `acpi_ds_resolve_package_element()`, which looks up the name relative to the stored prefix node, converts aliases to their targets, tries to resolve nodes to concrete data objects, and either replaces the reference with a value object or leaves object-like entities such as devices and methods as references. Unresolvable references are optionally downgraded to null entries when package-resolution errors are configured to be ignored.

## Dependencies
- ACPICA dispatcher and interpreter layers: `acdispat.h`, `acinterp.h`, `acparser.h`, `acnamesp.h`.
- Parse-tree services for AML op traversal and namespace association.
- Namespace lookup and pathname externalization for diagnostics.
- Reference-counting/object-allocation utilities for package elements and replacement objects.

## Integration Points
- Invoked from package/data-object evaluation paths during namespace loading and method execution.
- Feeds package objects into later interpreter consumers that expect `AOPOBJ_DATA_VALID` packages with normalized elements.
- Cooperates with module-level execution semantics by deferring resolution until all relevant tables are loaded.
- Relies on namespace objects created by `dswload.c` and `dswload2.c` and on runtime value resolution in the interpreter.

## Risks
- Reference-count repair for preexisting packages is subtle; incorrect propagation can leak or prematurely free shared elements.
- The deliberate tolerance of malformed package lengths improves compatibility but can hide firmware defects and complicate reasoning about actual AML intent.
- Expression-in-package handling explicitly returns `AE_SUPPORT`; callers that assume arbitrary term-arg support inside packages may break.
- Deferred module-level resolution means consumers must respect `AOPOBJ_DATA_VALID` and not treat partially initialized packages as final.

## Test/Build Signals
- Strong runtime signals come from `ACPI_EXCEPTION`, `ACPI_ERROR`, `ACPI_INFO`, and parse/debug traces around truncation, padding, and resolution failures.
- Useful regression cases are packages with forward references, aliases, nested packages, mismatched `NumElements`, unresolved references, and method references embedded in package elements.
- The file is always compiled as part of ACPICA dispatcher support and has no notable local build-time feature guards beyond standard ACPICA configuration.

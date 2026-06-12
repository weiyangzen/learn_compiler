# Research: sources/linux/drivers/acpi/acpica/nsarguments.c

**Purpose**
This file validates caller-supplied arguments and AML-declared signatures for ACPI predefined names, separating ACPI-spec compliance checks from ordinary method arity checks.

**Important APIs/Data Structures**
- `acpi_ns_check_argument_types(struct acpi_evaluate_info *info)`.
- `acpi_ns_check_acpi_compliance(char *pathname, struct acpi_namespace_node *node, const union acpi_predefined_info *predefined)`.
- `acpi_ns_check_argument_count(...)`.
- Uses `struct acpi_evaluate_info`, namespace node flags such as `ANOBJ_EVALUATED`, and predefined metadata from `acpredef.h`.

**Control Flow**
Type checking only runs for predefined names and is suppressed after the first flagged evaluation to avoid repeated warnings. ACPI compliance checking compares AML-declared method arity or object kind against what the spec requires for that predefined name, including the “minimum arg count” escape for methods like `_SCP`. Argument-count checking then validates the actual caller-supplied parameter count: against AML declarations for non-predefined names, or against ACPI-required counts for predefined names.

**Dependencies**
Depends on predefined-method metadata macros like `METHOD_GET_ARG_COUNT` and `METHOD_GET_NEXT_TYPE`, namespace node/object state, and ACPICA warning/reporting helpers.

**Integration Points**
`nseval.c` invokes these checks before executing a method or resolving a non-method object. The file therefore sits directly on the evaluation fast path for user-visible ACPI method calls.

**Risks**
Warnings are suppressed after `ANOBJ_EVALUATED` is set, which reduces log spam but can hide repeated bad firmware behavior after the first hit. Misinterpreting minimum-count semantics would also produce false-positive BIOS diagnostics.

**Test/Build Signals**
Good coverage points include predefined vs non-predefined methods, non-method objects receiving arguments, too-few vs too-many argument cases, and mixed-type argument lists where only some entries violate the predefined signature.

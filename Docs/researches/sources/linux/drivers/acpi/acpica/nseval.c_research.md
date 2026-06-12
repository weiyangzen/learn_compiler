# Research: sources/linux/drivers/acpi/acpica/nseval.c

**Purpose**
This file is the central ACPICA namespace evaluation entry point. It resolves a target node, validates arguments, executes methods or resolves object values, and performs predefined-name return checking.

**Important APIs/Data Structures**
- `acpi_ns_evaluate(struct acpi_evaluate_info *info)`.
- Uses `struct acpi_evaluate_info` fields for prefix node, relative pathname, parameters, return object, and flags.
- Interacts with namespace nodes, attached operand objects, predefined metadata, and interpreter locking.

**Control Flow**
The function validates `info`, resolves the target node when not supplied, dereferences method aliases, initializes bookkeeping (`obj_desc`, flags, full pathname, parameter count), and caps arguments at `ACPI_METHOD_NUM_ARGS`. It then calls `acpi_ns_check_acpi_compliance`, `acpi_ns_check_argument_count`, and `acpi_ns_check_argument_types`. Evaluation splits three ways: unsupported object kinds return `AE_TYPE`; methods enter the interpreter and call `acpi_ps_execute_method`; other objects enter the interpreter and resolve node-to-value through `acpi_ex_resolve_node_to_value`, returning `AE_CTRL_RETURN_VALUE`. Finally it invokes `acpi_ns_check_return_value`, optionally discards ignored return objects, normalizes `AE_CTRL_RETURN_VALUE` to `AE_OK`, cleans up failed returns, logs exit, and frees the pathname buffer.

**Dependencies**
Depends on namespace lookup, attached-object access, predefined-name matching, argument/return validators, method execution, value resolution, and interpreter enter/exit services.

**Integration Points**
This is the evaluation hub used by sleep preparation, namespace initialization, and general `acpi_evaluate_object` call chains. It is where namespace, interpreter, and predefined-repair subsystems meet.

**Risks**
Because it sits on the hot path for all namespace evaluation, mistakes in alias resolution, interpreter locking, or return-object ownership can break broad swaths of ACPICA behavior.

**Test/Build Signals**
Critical coverage includes method aliases, too many arguments, non-evaluable object types, ignored return values, predefined repair paths, and cleanup after interpreter or validation failures.

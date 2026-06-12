# Research: sources/linux/drivers/acpi/acpica/nsparse.c

**Purpose**
This file connects namespace loading to AML parsing/execution. In the current configuration it executes a whole table as a pseudo-method to support module-level AML code during load.

**Important APIs/Data Structures**
- `acpi_ns_execute_table(u32 table_index, struct acpi_namespace_node *start_node)`.
- `acpi_ns_one_complete_parse(...)`: alternate full-parse path for pass-based parsing.
- `acpi_ns_parse_table(...)`: current top-level parse entry.
- Uses `struct acpi_table_header`, temporary method operand objects, `struct acpi_evaluate_info`, parse roots, and walk states.

**Control Flow**
Table execution fetches the table, validates header length, derives AML start/length after the header, gets the owner ID, creates a temporary method object flagged `ACPI_METHOD_MODULE_LEVEL`, builds evaluation info rooted at `start_node`, and calls `acpi_ps_execute_table`. The alternate pass-based parser creates a root parse op and walk state, initializes an AML walk, enables namespace override for OSDT pass 1, optionally pushes `start_node` on the scope stack, and parses AML under the interpreter. `acpi_ns_parse_table` currently chooses the execute-table path rather than two-pass parsing.

**Dependencies**
Depends on table lookup, owner ID retrieval, parser and dispatcher walk-state constructors, interpreter locking, and pathname helpers for evaluation logging.

**Integration Points**
This is the parse-time backend used by `nsload.c`. Its current single-pass, module-level-execution design materially affects namespace population order and forward-reference behavior seen by the rest of ACPICA.

**Risks**
Changing between execute-table and pass-based parsing changes semantics for module-level code and namespace visibility. Temporary method setup and cleanup are also ownership-sensitive.

**Test/Build Signals**
Important tests include malformed table headers, module-level AML side effects during load, OSDT override behavior in pass-based mode, and cleanup after parse or execution failures.

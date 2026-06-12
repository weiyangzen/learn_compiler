# Research: sources/linux/drivers/acpi/acpica/pstree.c

## Purpose
`pstree.c` implements structural helpers for ACPICA parse trees. It retrieves nth arguments from parse ops, appends new arguments while maintaining parent links, and performs iterative depth-first tree traversal over parse objects.

## Important APIs/Data Structures
- `acpi_ps_get_arg()` returns the nth linked argument of a parse op if that opcode class supports child arguments.
- `acpi_ps_append_arg()` appends an argument or argument list to an op and updates parent pointers plus `arg_list_length`.
- `acpi_ps_get_depth_next()` walks a parse subtree in depth-first order without recursion.
- Under `ACPI_OBSOLETE_FUNCTIONS`, `acpi_ps_get_child()` provides a class-specific child accessor for older consumers.
- All logic is driven by `union acpi_parse_object` plus opcode metadata fetched from `acpi_ps_get_opcode_info()`.

## Control Flow
- Argument retrieval first rejects unknown opcodes or opcodes without `AML_HAS_ARGS`, then walks the singly linked `common.value.arg` chain to the requested index.
- Appending arguments either attaches the new arg list as the first child or extends the final sibling in the existing child list, then walks the appended chain to assign parents and increment argument-count bookkeeping.
- Depth-first iteration first descends to the first child, then siblings, then climbs to parent siblings until it reaches the specified origin and returns `NULL`.

## Dependencies
- Includes parser, AML-code, and convert headers.
- Depends on opcode descriptors from `psopinfo.c` to know whether a parse object can legally have arguments.
- Uses parse-object structure conventions established by `psutils.c` and `psobject.c`.

## Integration Points
- Parser construction in `psargs.c` and `psobject.c` uses `acpi_ps_append_arg()` whenever decoded AML produces child operands.
- Parse-tree deletion and debugging logic in other modules use `acpi_ps_get_arg()` and depth-first traversal patterns defined here.
- `arg_list_length` maintained here feeds later decisions such as target-operand classification in `psobject.c`.

## Risks
- Because child lists are singly linked, append is O(n); acceptable for ACPICA parse trees, but it relies on modest child counts.
- If an opcode’s metadata incorrectly omits `AML_HAS_ARGS`, these helpers quietly return no children and later parser logic will misbehave.
- Parent-link and `arg_list_length` updates happen while traversing the appended chain, so malformed pre-linked argument lists can propagate structural corruption.

## Test/Build Signals
- The functions are simple but heavily relied upon, so indirect coverage is broad across parser construction and parse-tree teardown.
- Debug/entry tracing is present, but there is no dedicated validation of tree invariants in this file.
- The obsolete child-accessor block is a maintenance signal that the current preferred interface is generic argument traversal, not opcode-specific child APIs.

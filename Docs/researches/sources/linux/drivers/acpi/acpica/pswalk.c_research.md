# Research: sources/linux/drivers/acpi/acpica/pswalk.c

## Purpose
`pswalk.c` implements parse-tree destruction. It iteratively walks a parse subtree and frees every parse object in depth-first order, with optional debug printing of the tree as it is traversed.

## Important APIs/Data Structures
- `acpi_ps_delete_parse_tree()` is the only routine in the file.
- It traverses `union acpi_parse_object` links through child arguments (`acpi_ps_get_arg()`), sibling `common.next`, and parent `common.parent`.
- When debug tree printing is enabled, it also uses `acpi_ps_get_opcode_name()` to emit readable node names.

## Control Flow
- The function starts at `subtree_root` and uses an iterative descent/ascent loop instead of recursion.
- On the descending path it optionally prints the current node, then descends to the first child if one exists.
- When a node has no more children, it records sibling and parent pointers, frees the current op with `acpi_ps_free_op()`, and then either moves to the sibling or climbs back to the parent.
- The traversal stops exactly when the original subtree root has been freed.

## Dependencies
- Includes parser/common headers plus `amlcode.h` for special-case debug printing of namepath and string ops.
- Depends on `pstree.c` for child retrieval and `psutils.c` for freeing parse objects.

## Integration Points
- Called by parser completion/unwind paths in `psparse.c`, `psobject.c`, and external parse execution helpers in `psxface.c`.
- This is the final memory-reclamation step for parse trees after a method/table parse finishes or aborts.

## Risks
- The function assumes parse-tree structural invariants are intact; cycles or corrupted parent/sibling links would break traversal or double-free nodes.
- Freeing the tree invalidates all parse-op pointers immediately, so callers must not retain references past this call.
- Debug printing peeks into name/string payload fields, so malformed partially initialized nodes can make diagnostics noisy even if freeing still succeeds.

## Test/Build Signals
- The function is small and well-instrumented with parse-tree debug output hooks.
- It has no self-test support; coverage comes from every successful or failed parse that tears down a parse tree.
- The non-recursive implementation signals an intentional avoidance of deep call stacks for arbitrarily nested AML.

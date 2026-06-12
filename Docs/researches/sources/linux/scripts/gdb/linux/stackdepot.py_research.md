# Research: sources/linux/scripts/gdb/linux/stackdepot.py

## Purpose
`stackdepot.py` decodes Linux stack depot handles in GDB and prints the saved instruction addresses as disassembly lines.

## Important APIs/Data Structures
When `CONFIG_STACKDEPOT` is enabled, the file caches `struct stack_record` and defines `DEPOT_STACK_ALIGN`. Public helpers are `stack_depot_fetch(handle)` and `stack_depot_print(handle)`. It registers `lx-stack_depot_lookup`.

## Control Flow
`stack_depot_fetch()` validates that stack depot is not disabled, casts the handle to `union handle_parts`, computes pool index and byte offset, checks bounds against `pools_num`, indexes `stack_pools`, and returns the stack entries plus entry count. `stack_depot_print()` loops over entries and runs `gdb.execute("x /i ...")`. The command parses one hex handle and delegates to the printer.

## Dependencies
The script depends on GDB-visible `stack_depot_disabled`, `union handle_parts`, `pools_num`, and `stack_pools`, plus `linux.utils` integer types and `linux.constants`.

## Integration Points
`page_owner.py` and `slab.py` call `stack_depot_print()` to show allocation/free stacks. The command also supports direct manual lookup.

## Risks
Handle encoding must match the target kernel. Out-of-bounds pool indexes and invalid memory are reported but may produce partial output. Without `CONFIG_STACKDEPOT`, the command is not registered and helper calls raise `GdbError`.

## Test/Build Signals
Validate with known stack handles from page owner or SLUB debug output. Expected output is a sequence of disassembled instruction addresses, and invalid handles should fail cleanly rather than reading arbitrary memory.

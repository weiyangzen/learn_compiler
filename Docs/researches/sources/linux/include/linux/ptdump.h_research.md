# Research: sources/linux/include/linux/ptdump.h

## Purpose
Declares generic page-table dump traversal interfaces and write-execute checking support.

## Important APIs/Data Structures
`struct ptdump_range` describes address ranges. `struct ptdump_state` carries note callbacks for each page-table level, effective protection callbacks, flush callback, and range pointer. APIs are `ptdump_walk_pgd_level_core()`, `ptdump_walk_pgd()`, `ptdump_check_wx()`, and `debug_checkwx()`.

## Control Flow
Walkers descend page-table levels and invoke state callbacks with entries at PTE through PGD granularity. `debug_checkwx()` calls `ptdump_check_wx()` only when `CONFIG_DEBUG_WX` is enabled.

## Dependencies
Includes `linux/mm_types.h` and references seq_file, mm_struct, and architecture page-table entry types.

## Integration Points
Architecture page-table dump code, debugfs/proc output, and W+X permission checking integrate here.

## Risks
Callbacks must handle architecture-specific page-table encodings and huge mappings. Debug W+X checks must not disturb live page tables.

## Test/Build Signals
Architecture builds that implement ptdump plus `CONFIG_DEBUG_WX` boot checks are key signals.

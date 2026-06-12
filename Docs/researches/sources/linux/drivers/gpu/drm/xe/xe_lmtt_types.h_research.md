# Research: sources/linux/drivers/gpu/drm/xe/xe_lmtt_types.h

## Purpose
`xe_lmtt_types.h` defines the core data structures and variant operation table used by the Local Memory Translation Table manager.

## Important APIs/Data Structures
`struct xe_lmtt` stores the root page directory pointer and selected ops table. `struct xe_lmtt_pt` represents one LMTT table level, holding the level number, backing BO, and flexible child table array for non-leaf levels. `struct xe_lmtt_ops` contains variant callbacks for root level, entry count, entry size, shift, index, and PTE encoding.

The header exports `lmtt_2l_ops` and `lmtt_ml_ops` and defines `LMTT_PTE_INVALID` as zero.

## Control Flow
`xe_lmtt.c` initializes `struct xe_lmtt` by selecting one ops table, allocating a root `struct xe_lmtt_pt`, and then recursively allocating or freeing child `xe_lmtt_pt` objects as VF ranges are prepared and dropped.

## Dependencies
The header includes `<linux/types.h>` and forward-declares `struct xe_bo`, `struct xe_lmtt`, `struct xe_lmtt_pt`, and `struct xe_lmtt_ops`.

## Integration Points
Variant implementation files fill `struct xe_lmtt_ops`. SR-IOV PF tile state embeds `struct xe_lmtt`, and memory assignment code passes `struct xe_bo` objects for population.

## Risks
The flexible array `entries[]` is sized based on the current level's entry count. Code must allocate it only for non-leaf tables and must not index beyond the ops-reported count. Root index zero is unused because VF IDs are one-based.

## Test/Build Signals
Compile-time type consistency is exercised by all LMTT implementation files. KUnit and SR-IOV runtime tests should validate that the tree shape matches the selected ops table.

# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_ooo.h

## Purpose
`qed_ooo.h` defines the internal data model and APIs for QED out-of-order TCP buffer management.

## Important APIs/Data Structures
- `QED_MAX_NUM_ISLES`, `QED_MAX_NUM_OOO_HISTORY_ENTRIES`, `QED_OOO_LEFT_BUF`, and `QED_OOO_RIGHT_BUF` define OOO capacity and insertion-side constants.
- `struct qed_ooo_buffer` holds DMA address, virtual address, size, packet metadata, VLAN, parse flags, and list linkage.
- `struct qed_ooo_isle` groups ordered buffers.
- `struct qed_ooo_archipelago` stores a per-connection list of isles.
- `struct qed_ooo_history` stores recent `struct ooo_opaque` CQEs.
- `struct qed_ooo_info` owns free/ready/isle lists, arrays, counters, and CID base metadata.

## Control Flow
The header exposes real OOO functions when `CONFIG_QED_OOO` is enabled and static inline stubs otherwise. Disabled stubs either do nothing, return `-EINVAL`, or return `NULL` depending on the operation.

## Dependencies
It depends on Linux type/list/slab headers and QED core types. The `struct ooo_opaque` type is expected from included QED firmware definitions through `qed.h` and related compilation context.

## Integration Points
The header is included by OOO implementation and protocol code that allocates OOO state, receives OOO indications, and moves buffers through free, ready, and per-CID isle lists. It gives other QED modules access to OOO management without exposing implementation helpers such as archipelago lookup.

## Risks
The API exposes raw list-based structures, so misuse by callers can corrupt list membership. Disabled stubs may hide feature absence until runtime if callers do not handle `-EINVAL` or `NULL`. Counters in `qed_ooo_info` are maintained manually by implementation code and can drift if new callers manipulate lists directly.

## Test/Build Signals
Compile both `CONFIG_QED_OOO=y` and disabled configurations. Runtime validation should cover adding, joining, deleting, and releasing isles while checking list emptiness and buffer ownership after teardown.

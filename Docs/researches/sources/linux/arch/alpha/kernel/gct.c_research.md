# Research: sources/linux/arch/alpha/kernel/gct.c

## Purpose
This file implements a recursive search helper for Alpha GCT version 6 node trees. It validates the node header and walks sibling/child links while invoking user-supplied callbacks for matching node types/subtypes.

## Important APIs/Data Structures
- `gct6_find_nodes(gct6_node *node, gct6_search_struct *search)`: sole exported traversal routine.
- `gct6_node`: expected to contain `magic`, `type`, `subtype`, `next`, and `child` fields.
- `gct6_search_struct`: array-like search specification containing desired `type`, `subtype`, and optional `callout`.
- `GCT_NODE_MAGIC` and `GCT_NODE_PTR()` from `<asm/gct.h>`.

## Control Flow
The function first validates the current node’s magic number and fails with `-EINVAL` if it does not match `GCT_NODE_MAGIC`. It then iterates the search specification until it reaches an all-zero terminator. For each wanted entry, it compares node type and subtype and invokes the callback if matched. After processing the current node, it recurses into the sibling chain first (`node->next`) and then the child chain (`node->child`), OR-ing together descendant status values.

## Dependencies
- GCT data structures/macros from `<asm/gct.h>`.
- Firmware/platform context via `<asm/hwrpb.h>`.
- Kernel error codes and printk from standard kernel headers.

## Integration Points
- Provides a reusable traversal primitive for Alpha firmware or platform-discovery code that needs to locate GCT-described components.
- Callback-driven design lets callers project custom behavior without duplicating tree walking.

## Risks
- Recursive traversal assumes the GCT graph is a well-formed tree; cycles or corrupted offsets would recurse indefinitely or fault.
- Search termination depends on a `(type | subtype) == 0` sentinel entry.
- The function reports an invalid root magic immediately and does not attempt partial recovery.

## Test/Build Signals
- Build signals: small standalone C function with clear header dependencies.
- Runtime signals: invalid GCT magic emits `"GCT invalid"` to the kernel log.
- No tests are included; validation is successful callback discovery on real or emulated GCT trees.

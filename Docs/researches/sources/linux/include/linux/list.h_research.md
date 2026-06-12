# Research: sources/linux/include/linux/list.h

## Purpose
Provides Linux's generic intrusive list primitives: circular doubly linked lists through `struct list_head` and null-terminated hashed lists through `struct hlist_head`/`struct hlist_node`. It is foundational infrastructure for kernel containers, queues, registries, and object lifecycles.

## Important APIs/Data Structures
Major APIs include `LIST_HEAD_INIT`, `LIST_HEAD`, `INIT_LIST_HEAD`, `list_add`, `list_add_tail`, `list_del`, `list_replace`, `list_move`, `list_splice*`, `list_cut*`, `list_empty*`, `list_entry`, and the `list_for_each*` family. Hlist APIs include `INIT_HLIST_HEAD`, `INIT_HLIST_NODE`, `hlist_add_head`, `hlist_del`, `hlist_add_before`, `hlist_move_list`, and `hlist_for_each*`.

## Control Flow
List operations update neighboring `next`/`prev` or `next`/`pprev` pointers directly. Hardened builds route add/delete operations through validation helpers before pointer mutation. Iteration macros expand to `for` loops and rely on caller-provided locking or single-threaded ownership.

## Dependencies
Includes `container_of`, `types`, `stddef`, `poison`, `const`, and `asm/barrier.h`. Uses `WRITE_ONCE`, `READ_ONCE`, `smp_store_release`, poison pointers, and optional `CONFIG_LIST_HARDENED`/`CONFIG_DEBUG_LIST`.

## Integration Points
Nearly every subsystem embeds list nodes in its own objects and recovers the containing object with `container_of`. This header also underpins several other files in this work item, including LRU, livepatch, lockdep, and LSM hook structures.

## Risks
The API is intrusive and does not own memory; deleting or moving nodes twice corrupts links unless callers use `_init` variants carefully. Lockless readers require the release/acquire variants or external RCU conventions. Safe iteration macros are required when deleting during traversal.

## Test/Build Signals
Compile failures usually expose missing type definitions or misuse of member names. Runtime validation appears through DEBUG_LIST/LIST_HARDENED warnings, poison pointer faults, or list corruption reports.

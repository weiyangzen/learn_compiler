# Research: sources/linux/include/linux/llist.h

## Purpose
Defines a lockless NULL-terminated singly linked list for multi-producer patterns and limited consumer patterns using atomic `cmpxchg`/`xchg`.

## Important APIs/Data Structures
`struct llist_head` stores `first`; `struct llist_node` stores `next`. APIs include `LLIST_HEAD_INIT`, `LLIST_HEAD`, `init_llist_head`, `init_llist_node`, `llist_on_list`, `llist_empty`, `llist_add`, `llist_add_batch`, `llist_del_all`, `llist_del_first`, `llist_del_first_init`, `llist_del_first_this`, `llist_reverse_order`, and iteration macros over detached nodes.

## Control Flow
Producers push nodes with `llist_add_batch`, retrying `try_cmpxchg` until the head is updated. Consumers can atomically detach all nodes with `xchg` or delete the first node through the external helper. Detached lists are traversed newest-to-oldest unless explicitly reversed.

## Dependencies
Includes atomic, container, stddef, and types headers. Relies on `READ_ONCE`, `WRITE_ONCE`, `try_cmpxchg`, and `xchg`.

## Integration Points
Used for deferred work queues, IRQ-safe producer queues, and structures such as `lwq` in this file set.

## Risks
Multiple consumers require locking for `llist_del_first` combinations as documented. Entries should generally be traversed only after detaching. NMI use depends on `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG`.

## Test/Build Signals
Concurrency tests should cover multi-producer add with `del_all`, single-consumer `del_first`, ordering after reversal, and `llist_on_list` after `llist_del_first_init`.

# Research: sources/linux/io_uring/slist.h

## Purpose
Provides small singly-linked list helpers for io-wq work lists and stacks used by io_uring completion/work queues.

## Important APIs/Data Structures
Macros include `__wq_list_for_each`, `wq_list_for_each`, `wq_list_empty`, and `INIT_WQ_LIST`. Inline helpers are `wq_list_add_after`, `wq_list_add_tail`, `wq_list_cut`, `wq_stack_add_head`, `wq_list_del`, `wq_stack_extract`, and `wq_next_work`. They operate on `struct io_wq_work_node`, `struct io_wq_work_list`, and `struct io_wq_work`.

## Control Flow
The helpers maintain `first` and `last` pointers for FIFO lists and `next` pointers for stack extraction. Tail insertion initializes `node->next`, cut/delete repairs the list head or predecessor and updates `last`, and stack extraction pops the entry after a sentinel node.

## Dependencies
Includes `linux/io_uring_types.h` for work-node types and uses `READ_ONCE`/`WRITE_ONCE` conventions for shared-list visibility.

## Integration Points
Used by io_uring/io-wq code paths that batch completion requests or worker items, including IOPOLL completion list handling in `rw.c`.

## Risks
These helpers are minimal and do not lock; callers must provide synchronization. Incorrect predecessor arguments to `wq_list_cut`/`wq_list_del` can corrupt `last` or orphan nodes.

## Test/Build Signals
Build validates inline users. Runtime signals are stable completion batching and no list corruption under io-wq and IOPOLL stress.

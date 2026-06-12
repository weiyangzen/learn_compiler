# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/queue/src/queue.c

## Purpose
This file implements queue initialization and circular-buffer operations for local and remote CSS queues.

## Important APIs/data structures
It implements all public queue APIs over `ia_css_queue_t`. Local queues use `ia_css_circbuf_*` directly. Remote queues use `ia_css_queue_load()`, `ia_css_queue_store()`, `ia_css_queue_item_load()`, and `ia_css_queue_item_store()` from `queue_access.c`.

## Control flow
Local init creates a circular buffer from caller-supplied descriptor/elements. Remote init stores location, processor ID, and addresses. Enqueue/dequeue branch by queue type: local paths operate directly; remote paths snapshot descriptor fields, check full/empty, load/store one element at `end` or `start`, update the index modulo size, and store only changed descriptor fields. Query and peek follow the same local/remote split.

## Dependencies
It depends on circular-buffer helpers, math support for modular addition, queue access helpers, and kernel error codes.

## Integration points
Event queue and buffer queue code rely on this for host/SP communication. `queue_access.c` provides the hardware/memory-specific remote access layer.

## Risks
The source shows a duplicated comment terminator in `ia_css_queue_get_used_space()`, so compile validation is important. `ia_css_queue_peek()` uses `offset > num_elems`, which permits `offset == num_elems` even though that is one past the last used element. Unknown queue types often fall through to success in some paths, so validation is important.

## Test/build signals
Tests should compile this file, exercise enqueue/dequeue wraparound, full/empty boundaries, used/free counts, peek offsets including `num_elems`, remote descriptor load failures such as `-EDOM`, and invalid queue types.

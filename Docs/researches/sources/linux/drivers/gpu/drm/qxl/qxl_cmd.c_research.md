# Research: sources/linux/drivers/gpu/drm/qxl/qxl_cmd.c

## Purpose
This file implements QXL command, cursor, and release ring handling plus low-level port I/O commands for primary surfaces, memslots, update areas, surface allocation, and surface eviction.

## Important APIs/data structures
- `struct qxl_ring` wraps a shared `qxl_ring_header`, element size, ring length, notify port, waitqueue, and spinlock.
- `qxl_ring_create()`, `qxl_ring_push()`, `qxl_check_idle()`, and the internal `qxl_ring_pop()` manage producer/consumer rings.
- `qxl_push_command_ring_release()` and `qxl_push_cursor_ring_release()` package releases as `struct qxl_command`.
- `qxl_garbage_collect()` reaps completed releases from the release ring.
- `qxl_io_*()` functions write QXL I/O ports for update, OOM, flush, primary create/destroy, memslot add, reset, and monitor config.
- Surface ID APIs allocate, deallocate, create, destroy, update, evict, and reap surface IDs.

## Control flow
Ring push waits or spins until space is available, copies the element, advances `prod`, and notifies the host if requested. Garbage collection pops release IDs, follows chained release info records, frees releases, and wakes waiters. Surface creation allocates an ID, builds a surface command release, pushes it, and records hardware allocation state. Eviction/update paths flush host state before deallocating or reaping surface IDs.

## Dependencies
The file depends on QXL protocol structures from `qxl_dev.h`, driver state from `qxl_drv.h`, BO helpers from `qxl_object.h`, wait queues, spinlocks, I/O port writes, and release helpers.

## Integration points
KMS setup creates rings from `qxl_ram_header`. Display, ioctl, draw, and release code push releases through this file. IRQ handling wakes the wait queues used by command and cursor ring operations.

## Risks
Ring arithmetic assumes power-of-two element counts and correct host-shared headers. Non-sleeping contexts busy-wait with `udelay(1)`. The physical address helper has a noted locking TODO in the header. Surface reaping must avoid freeing surfaces still referenced by the host.

## Test/build signals
Build requires command and protocol structures to match. Runtime signals include successful ring creation, no stalls in `qxl_ring_push()`, release ring garbage collection freeing releases, and correct host response to primary, memslot, and surface I/O commands.

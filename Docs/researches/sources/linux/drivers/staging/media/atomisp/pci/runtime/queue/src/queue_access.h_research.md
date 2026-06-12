# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/queue/src/queue_access.h

## Purpose
This private header defines the concrete queue handle layout and low-level remote/local circular-buffer access helpers.

## Important APIs/data structures
Ignore flags select which circular-buffer descriptor fields to skip during remote load/store. `QUEUE_CB_DESC_INIT()` zeros descriptor fields. `struct ia_css_queue` records queue type, location, processor ID, and either a local `ia_css_circbuf_t` or remote descriptor/element addresses. Functions load/store descriptors and individual items.

## Control flow
Queue operations in `queue.c` call `ia_css_queue_load()` to snapshot remote descriptors, manipulate head/tail locally, store elements, then call `ia_css_queue_store()` with ignore flags to update only changed fields.

## Dependencies
It depends on Linux error codes, type support, queue communication definitions, and circular-buffer types.

## Integration points
This header is included by the public `ia_css_queue.h` so `ia_css_queue_t` is a complete type to callers, and by `queue_access.c` for implementation.

## Risks
Because the internal structure is exposed through the public header include path, external code can depend on internals. Incorrect ignore flags can leave remote queue descriptors inconsistent.

## Test/build signals
Tests should cover descriptor load/store with each ignore-flag combination, local queue init/use, SP remote queue access, host DDR queue access, and unsupported ISP access.

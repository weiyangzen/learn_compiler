# Research: sources/linux/drivers/connector/Makefile

## Purpose
This Makefile fragment maps connector Kconfig selections to concrete kernel objects. It builds the generic connector core as `cn.o`, optionally builds the process-events producer, and defines the `cn.o` composite members.

## Important APIs/data structures
- `obj-$(CONFIG_CONNECTOR) += cn.o` emits the connector core object when enabled.
- `obj-$(CONFIG_PROC_EVENTS) += cn_proc.o` emits the process-events producer when enabled.
- `cn-y += cn_queue.o connector.o` declares that `cn.o` is linked from the callback-queue implementation and the main connector netlink core.

## Control flow
During kbuild, enabling `CONFIG_CONNECTOR` links `cn.o` from `cn_queue.o` and `connector.o`. Enabling `CONFIG_PROC_EVENTS` additionally compiles `cn_proc.o` as a separate object, which depends on the exported connector-core APIs.

## Dependencies
- Depends on symbols defined in `drivers/connector/Kconfig`.
- Depends on `cn_queue.c`, `connector.c`, and optionally `cn_proc.c` existing and exporting the expected symbols.

## Integration points
- Encodes the split between generic connector infrastructure and the specific proc-events client.
- Ensures `cn_proc.o` stays separate from `cn.o`, matching the runtime registration model in `cn_proc_init()`.

## Risks
- Moving symbols between `connector.c` and `cn_queue.c` without updating the `cn-y` list would break the core object link.
- `cn_proc.o` is not part of `cn.o`, so any unexported symbol dependency introduced there would fail at link time.

## Test/build signals
- Build signal: object presence is directly keyed off `CONFIG_CONNECTOR` and `CONFIG_PROC_EVENTS`.
- Link signal: `cn.o` succeeds only if `cn_queue.o` and `connector.o` resolve each other’s references.

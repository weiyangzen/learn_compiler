# Research: sources/linux/drivers/block/null_blk/null_blk.h

## Purpose
`null_blk/null_blk.h` is the internal shared header for the null block driver. It defines the core device, queue, command, and zone structures plus the cross-file function contracts used by `main.c`, zoned support, and trace code.

## Important APIs/data structures
- `struct nullb_cmd` is the blk-mq per-request payload carrying completion status, fake-timeout state, queue pointer, and the per-request high-resolution timer.
- `struct nullb_queue` stores the parent device pointer, requeue selection state, and the poll-mode completion list/lock.
- `struct nullb_zone` describes one zone’s type, condition, start, write pointer, length, capacity, and either a spinlock or mutex depending on whether the path can sleep.
- `struct nullb_device` is the configuration object: configfs group, optional fault configs, memory/cache radix trees, badblocks state, zoned metadata, size/queue parameters, topology settings, and feature booleans.
- `struct nullb` is the live instantiated disk: list membership, queue/disk pointers, tag set ownership, throttling state, cache flush position, lock, and queue array.
- Shared function contracts cover discard handling, command processing, badblock handling, memory-backed data handling, and zoned hooks such as `null_init_zoned_dev()` and `null_report_zones()`.

## Control flow
- The header itself is declarative, but it shapes the main runtime split between configuration (`struct nullb_device`) and instantiated block device (`struct nullb`).
- Request submission paths in `main.c` consume `struct nullb_cmd` and `struct nullb_queue`.
- Zoned mode consumers rely on the `#ifdef CONFIG_BLK_DEV_ZONED` interface set. When zoned support is not compiled, inline stubs return `-ENODEV`, `-EOPNOTSUPP`, or pass-through defaults.
- The block `report_zones` operation is wired through the `null_report_zones` symbol provided or nulled here.

## Dependencies
- Includes kernel block, blk-mq, timer, configfs, badblocks, fault-injection, spinlock, and mutex headers.
- Assumes the rest of the driver will provide the implementations declared here, particularly zoned support when enabled.

## Integration points
- `main.c` depends on these structure layouts for all primary logic.
- Zoned support source files consume and implement the zoned declarations.
- `trace.h` includes this header so tracepoints can inspect `struct nullb` and `struct nullb_cmd`.
- The configfs, blk-mq, and block-layer integrations all use types declared here.

## Risks
- The header carries a broad configuration surface in `struct nullb_device`; changes here affect configfs ABI expectations and many runtime paths simultaneously.
- `struct nullb_zone` has lock semantics that vary by mode, so callers must know whether they may sleep.
- The zoned stubs intentionally compile out functionality. Callers must handle `NULL`, `-ENODEV`, and `BLK_STS_NOTSUPP` correctly when zoned support is absent.

## Test/build signals
- Build signal is successful inclusion by `main.c` and optional zoned/trace sources.
- Runtime signal is indirect: the data structure layouts here determine whether command execution, polling, zoned reporting, and configfs-managed device state behave correctly.
- The inline zoned fallbacks provide explicit error messages such as `CONFIG_BLK_DEV_ZONED not enabled`, which are useful runtime diagnostics when feature mismatch occurs.

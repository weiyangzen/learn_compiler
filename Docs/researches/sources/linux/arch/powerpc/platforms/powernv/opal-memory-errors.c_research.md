# Research: sources/linux/arch/powerpc/platforms/powernv/opal-memory-errors.c

## Purpose
`opal-memory-errors.c` receives asynchronous OPAL memory error messages and translates them into Linux page-level hardware memory failure handling.

## Important APIs/Data Structures
- `struct OpalMsgNode`: queued copy of an incoming `struct opal_msg`.
- `opal_memory_err_list` plus `opal_mem_err_lock`: pending message queue protected by a spinlock.
- `handle_memory_error_event()`: decodes `struct OpalMemoryErrorData` for resilience and dynamic deallocation events.
- `memory_failure()`: Linux memory poisoning entry point called once per affected page.
- `opal_mem_err_nb`: notifier registered for `OPAL_MSG_MEM_ERR`.

## Control Flow
- `opal_mem_err_init()` registers the OPAL message notifier once at `machine_device_initcall`.
- `opal_memory_err_event()` runs in notifier context, filters for `OPAL_MSG_MEM_ERR`, copies the message with `GFP_ATOMIC`, queues it, and schedules work.
- `mem_error_work` executes `handle_memory_error()`, which drains the queue outside notifier context.
- Each message is cast to `OpalMemoryErrorData`; the physical address range is iterated page-by-page and passed to `memory_failure()`.

## Dependencies
- OPAL message-notifier infrastructure from `opal.c`.
- Linux workqueues, page management, and `memory_failure()`.
- PowerPC OPAL memory error structures from `asm/opal.h`.

## Integration Points
- Firmware-originated memory isolation/deallocation events reach Linux through the generic OPAL message delivery path.
- Linux hwpoison/memory-failure handling is the ultimate consumer.

## Risks
- The handler trusts firmware-provided physical ranges and processes them page-by-page; oversized ranges could be expensive.
- Queue allocation failure in notifier context drops the event after logging.
- Only specific OPAL memory error types are handled; unknown types are ignored.

## Test/Build Signals
- Built via `machine_device_initcall(powernv, opal_mem_err_init)`.
- Runtime signal is successful notifier registration and absence of `Can't register OPAL event notifier` errors.
- Functional testing would require injected OPAL memory error messages and observing `memory_failure()` effects.

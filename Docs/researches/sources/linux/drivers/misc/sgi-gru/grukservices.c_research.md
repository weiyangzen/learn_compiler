# Research: sources/linux/drivers/misc/sgi-gru/grukservices.c

## Purpose

This file implements kernel-side services that use SGI UV GRU hardware. It dynamically loads a per-blade kernel GRU context, lends per-CPU control block/data segment resources to synchronous helpers, reserves optional long-lived async resources, exposes GRU-backed message queues, and provides kernel quicktests through `gru_ktest()`.

## Important APIs/Data Structures

- `struct message_queue` and `struct message_header` define the in-memory GRU message queue format, including queue head, split-half status words, cursor pointers, and per-message `present`/`lines` state.
- `gru_create_message_queue()`, `gru_send_message_gpa()`, `gru_get_next_message()`, and `gru_free_message()` are the exported message queue API.
- `gru_read_gpa()` and `gru_copy_gpa()` expose GRU global physical address read/copy services used by XP/UV code.
- `gru_reserve_async_resources()`, `gru_lock_async_resource()`, `gru_wait_async_cbr()`, and release/unlock helpers reserve blade-local async CBR/DSR regions beyond the per-CPU kernel allocation.
- `gru_load_kernel_context()`, `gru_lock_kernel_context()`, and `gru_get_cpu_resources()` are the internal resource acquisition path.

## Control Flow

`gru_get_cpu_resources()` locks the current blade's kernel context, loading it on demand with `gru_load_kernel_context()` if no loaded `bs_kgts` exists. Loading allocates a kernel GTS, sizes CBR/DSR allocations from per-CPU plus async reservations, assigns a GRU context, and records base CB/DSR pointers for later per-CPU offsetting.

Message send copies the caller payload into a kernel DSR, stamps the header as full, emits a GRU `mesq` instruction, waits, and handles recoverable substatus cases. Queue-full handling may lock/switch queue halves, PUT-NACK handling can explicitly rewrite the target cache lines, and NOOP messages are used to trigger interrupts or repair queue state. Receive side walks `mq->next`, skips NOOPs, waits for both cache lines of two-line messages, and advances the cursor only when `gru_free_message()` is called.

GPA read/copy helpers acquire per-CPU GRU resources, issue `vload_phys` or `bcopy`, wait, copy results if idle, then unlock the kernel context. Quicktests exercise direct load/store, message queue fullness/drain, async completion interrupts, and copy semantics.

## Dependencies

The file depends on `grutables.h` for blade/GRU/GTS state, `grulib.h` for userspace constants, `grukservices.h` for exported API declarations, and `gru_instructions.h` for GRU instruction emitters. It uses UV topology helpers such as `uv_numa_blade_id()`, `uv_blade_processor_id()`, `uv_gpa()`, and `uv_blade_nr_possible_cpus()`.

## Integration Points

The exported symbols are consumed by kernel clients needing cross-partition messaging or remote GPA access, notably the SGI XP UV layer. It integrates with GRU context assignment/unload in `grumain.c`, global blade state in `gru_base[]`, and proc/stat counters via `STAT()`. `gru_kservices_exit()` frees idle kernel contexts and asserts no busy kernel contexts remain.

## Risks

The kernel context can be stolen or reloaded, so callers must honor lock/unlock pairing and tolerate sleep during acquisition. Message queue recovery paths are race-sensitive because partially written two-line messages, queue-half locks, and interrupt NOOPs must not expose incomplete payloads. `gru_wait_async_cbr()` assumes a valid completion pointer was supplied at reservation time. Error handling often maps hardware substatus into small `MQE_*` values, so unexpected CBS statuses can become BUG/panic paths.

## Test/Build Signals

Build coverage requires `CONFIG_SGI_GRU` paths and the GRU instruction/header definitions. Runtime signals include `gru_ktest()` cases 0 through 3, `gru_stats` counters such as `mesq_send_failed`, `copy_gpa`, and `read_gpa`, and successful XP UV remote memory operations that call `gru_read_gpa()` or `gru_copy_gpa()`.

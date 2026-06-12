# Research: sources/linux/crypto/jitterentropy-testing.c

## Purpose
- Implements the optional debugfs test interface for raw jitterentropy timing samples.
- Its job is to collect high-resolution timestamp values into a ring buffer and expose them to userspace in a controlled way for SP800-90B-style analysis without changing the core collector logic.

## Important APIs/Data Structures
- The central data structure is `struct jent_testing`, which combines a fixed-size ring buffer, reader/writer indices, an enable flag, a spinlock, and a wait queue.
- Exports `jent_raw_hires_entropy_store()`, `jent_testing_init()`, and `jent_testing_exit()`, while creating the debugfs file `jent_raw_hires` under a module-named directory when test support is enabled.

## Control Flow
- Writers call `jent_raw_hires_entropy_store()`, which forwards into `jent_testing_store()`; that function conditionally records samples either during boot-time one-shot collection or while runtime collection is enabled, then wakes blocked readers.
- Readers enter through the debugfs `.read` callback, which chunks data into aligned temporary buffers, waits for new samples if needed, and automatically transitions boot-time capture state before re-enabling or disabling runtime collection.

## Dependencies
- Depends on `debugfs`, userspace copy helpers, wait queues, spinlocks, and the shared declarations in `jitterentropy.h`.
- The interface is only meaningful when the main jitterentropy RNG calls `jent_raw_hires_entropy_store()` on each timestamp acquisition, so it is tightly coupled to the kernel-specific collector wrapper.

## Integration Points
- Acts as a diagnostic sidecar rather than a crypto primitive: the main RNG wrapper initializes and tears it down, and timing samples flow in from `jent_get_nstime()`.
- The `boot_raw_hires_test` module parameter provides a lightweight integration hook for boot-time capture without requiring a reader to enable runtime collection first.

## Risks
- The ring buffer is intentionally lossy and bounded; if readers are too slow or collection is left enabled, old samples are overwritten silently modulo the buffer mask.
- Because the interface exposes raw entropy-source observations, misuse in production could leak environmental timing patterns even though the data is meant only for testing.

## Test/Build Signals
- Build/runtime signals are the presence of the debugfs directory and readable `jent_raw_hires` file when the config option enables this interface.
- There are no self-tests in the file; practical validation is that boot/runtime sample collection can be read out in aligned 64-bit chunks without deadlocks or copy faults.

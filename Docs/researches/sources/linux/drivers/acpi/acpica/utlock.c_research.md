# Research: sources/linux/drivers/acpi/acpica/utlock.c

## Purpose
Implements a lightweight reader/writer lock abstraction on top of ACPICA OS mutex primitives.

## Important APIs/data structures
- Lifecycle: `acpi_ut_create_rw_lock()`, `acpi_ut_delete_rw_lock()`.
- Reader path: `acpi_ut_acquire_read_lock()`, `acpi_ut_release_read_lock()`.
- Writer path: `acpi_ut_acquire_write_lock()`, `acpi_ut_release_write_lock()`.
- Core state: `struct acpi_rw_lock` with `reader_mutex`, `writer_mutex`, and `num_readers`.

## Control flow
Creation zeroes reader count and creates two OS mutexes. Reader acquisition serializes on `reader_mutex`, increments `num_readers`, and only the first reader acquires the writer mutex before releasing the reader mutex. Reader release reacquires `reader_mutex`, decrements the reader count, and only the last reader releases the writer mutex. Writer acquisition/release simply operate on `writer_mutex`, giving exclusive access against both other writers and any readers once the first-reader gate is active.

## Dependencies
- OSL mutex APIs: `acpi_os_create_mutex`, `acpi_os_delete_mutex`, `acpi_os_acquire_mutex`, `acpi_os_release_mutex`.
- Wait semantics via `ACPI_WAIT_FOREVER`.

## Integration points
Provides a reusable internal synchronization primitive for ACPICA components that need many-reader/one-writer semantics without host-specific lock implementations.

## Risks
- The algorithm can starve writers under sustained reader load; the file explicitly accepts that tradeoff.
- Failure between creating the reader and writer mutex leaves a partially initialized lock for the caller to handle.
- No internal misuse checks exist for underflowing `num_readers` or double releases.

## Test/build signals
- Useful tests: first-reader acquisition of writer mutex, last-reader release, concurrent read sharing, writer exclusion, and failure handling on mutex-creation/acquisition errors.

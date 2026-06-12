# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/child.h

## Purpose
Provides shared-memory semaphore synchronization helpers and failure macros for parent/child ptrace tests.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct child_sync`.
- Important functions/entry points: `init_child_sync()`, `destroy_child_sync()`, `wait_child()`, `prod_child()`, `wait_parent()`, `prod_parent()`.
- Important macros/constants: `CHILD_FAIL_IF`, `PARENT_FAIL_IF`, `PARENT_SKIP_IF_UNSUPPORTED`.

## Control Flow
Parent and child alternately wait/post process-shared semaphores, with fail/skip macros setting shared give-up flags before waking the other side. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<stdio.h>`, `<stdbool.h>`, `<semaphore.h>`.
- Depends on POSIX unnamed semaphores in process-shared mode.

## Integration Points
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.

## Risks
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.

## Test/Build Signals
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.

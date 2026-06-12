# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/core-pkey.c

## Purpose
Verifies PowerPC protection-key register state in generated core files by crashing a child and inspecting NT_PPC_PKEY notes.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct shared_info`, `struct child_sync`, `struct rlimit`, `struct stat`.
- Important functions/entry points: `increase_core_file_limit()`, `child()`, `try_core_file()`, `check_core_file()`, `parent()`, `write_core_pattern()`, `setup_core_pattern()`, `core_pkey()`, `main()`.
- Important macros/constants: `CORE_FILE_LIMIT`.
- Uses ptrace request paths and PowerPC debug/register structures to inspect or modify tracee state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. Tests fork a child or create workload threads, attach or configure perf/ptrace state, drive watched memory/register operations, then validate observed stops, counts, or saved register/core state. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<limits.h>`, `<linux/kernel.h>`, `<sys/mman.h>`, `<sys/types.h>`, `<sys/stat.h>`, `<sys/time.h>`, `<sys/resource.h>`, `<fcntl.h>`, `<unistd.h>`, `"ptrace.h"`, `"child.h"`, `"pkeys.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `ptrace.h`, `child.h`, `pkeys.h`.
- Depends on mmap/mprotect behavior for sample buffers, shared synchronization memory, or protected-page fault tests.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.

## Risks
- Process tests are sensitive to synchronization errors and must clean up children on early failure paths.
- mmap buffer parsing and protected-page tests depend on page size, memory ordering, and correct signal/fault metadata.
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.

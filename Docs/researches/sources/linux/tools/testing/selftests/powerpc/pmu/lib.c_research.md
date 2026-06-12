# Research: sources/linux/tools/testing/selftests/powerpc/pmu/lib.c

## Purpose
Provides shared PMU selftest process-synchronization, CPU-eater, /proc maps parsing, and perf_event_paranoid helpers.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct addr_range`.
- Important functions/entry points: `sync_with_child()`, `wait_for_parent()`, `notify_parent()`, `notify_parent_of_error()`, `wait_for_child()`, `kill_child_and_wait()`, `eat_cpu_child()`, `eat_cpu()`, `parse_proc_maps()`, `require_paranoia_below()`.
- Important macros/constants: `PARENT_TOKEN`, `CHILD_TOKEN`, `PARANOID_PATH`.

## Control Flow
Pipe helpers exchange single-byte tokens, child helpers wait/notify/exit, and the CPU-eater forks a load process around a supplied test callback. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<errno.h>`, `<sched.h>`, `<setjmp.h>`, `<stdlib.h>`, `<sys/wait.h>`, `"utils.h"`, `"lib.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `utils.h`, `lib.h`.

## Integration Points
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.

## Risks
- Raw PMU event encodings are architecture- and platform-specific; incorrect PVR/HWCAP gating can turn a valid test into a false failure.
- Process tests are sensitive to synchronization errors and must clean up children on early failure paths.

## Test/Build Signals
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.

# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/perf-hwbreak.c

## Purpose
Exercises perf hardware breakpoint events across process and system-wide modes, different access types, exclude_user handling, DAWR ranges, and multi-watchpoint cases.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct perf_event_attr`, `struct rlimit`, `struct ppc_debug_info`.
- Important functions/entry points: `perf_event_attr_set()`, `perf_process_event_open_exclude_user()`, `perf_process_event_open()`, `perf_cpu_event_open()`, `close_fds()`, `read_fds()`, `reset_fds()`, `enable_fds()`, `disable_fds()`, `perf_systemwide_event_open()`, `breakpoint_test()`, `perf_breakpoint_supported()`, plus additional local helpers.
- Important macros/constants: `PPC_DEBUG_FEATURE_DATA_BP_ARCH_31`, `MAX_LOOPS`, `DAWR_LENGTH_MAX`.
- Touches Linux perf ABI objects such as `struct perf_event_attr`, raw PMU `config` values, sampling fields, breakpoint fields, or `perf_event_open`.
- Uses ptrace request paths and PowerPC debug/register structures to inspect or modify tracee state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. Tests fork a child or create workload threads, attach or configure perf/ptrace state, drive watched memory/register operations, then validate observed stops, counts, or saved register/core state. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run.

## Dependencies
- Direct includes: `<unistd.h>`, `<assert.h>`, `<sched.h>`, `<stdio.h>`, `<stdlib.h>`, `<signal.h>`, `<string.h>`, `<sys/ioctl.h>`, `<sys/wait.h>`, `<sys/ptrace.h>`, `<sys/resource.h>`, `<sys/sysinfo.h>`, `<asm/ptrace.h>`, `<elf.h>`, `<pthread.h>`, `<sys/syscall.h>`, `<linux/perf_event.h>`, `<linux/hw_breakpoint.h>`, plus more.
- Local dependencies stay within the PowerPC selftest support layer, notably `utils.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.
- Depends on pthreads for multi-threaded breakpoint workload coverage.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.

## Risks
- Process tests are sensitive to synchronization errors and must clean up children on early failure paths.
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.

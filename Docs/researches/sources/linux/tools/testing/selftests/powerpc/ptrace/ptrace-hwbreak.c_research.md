# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-hwbreak.c

## Purpose
Tests ptrace hardware breakpoint setup, exact and ranged watchpoints, DAWR-specific behavior, unaligned ranges, and debug-register compatibility paths.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct gstruct`, `struct ppc_debug_info`, `struct ppc_hw_breakpoint`.
- Important functions/entry points: `get_dbginfo()`, `dawr_present()`, `write_var()`, `read_var()`, `test_workload()`, `check_success()`, `ptrace_set_debugreg()`, `ptrace_sethwdebug()`, `ptrace_delhwdebug()`, `test_set_debugreg()`, `test_set_debugreg_kernel_userspace()`, `get_ppc_hw_breakpoint()`, plus additional local helpers.
- Important macros/constants: `SPRN_PVR`, `PVR_8xx`, `DAWR_MAX_LEN`, `A_LEN`, `B_LEN`, `DABR_READ_SHIFT`, `DABR_WRITE_SHIFT`, `DABR_TRANSLATION_SHIFT`.
- Reads or writes PowerPC SPRs through `mfspr()`/`mtspr()` for MMCR, PMC, BESCR, EBB, or PVR state.
- Uses ptrace request paths and PowerPC debug/register structures to inspect or modify tracee state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. Tests fork a child or create workload threads, attach or configure perf/ptrace state, drive watched memory/register operations, then validate observed stops, counts, or saved register/core state. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run.

## Dependencies
- Direct includes: `<sys/ptrace.h>`, `<unistd.h>`, `<stddef.h>`, `<sys/user.h>`, `<stdio.h>`, `<stdlib.h>`, `<signal.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<sys/syscall.h>`, `<linux/limits.h>`, `"ptrace.h"`, `"reg.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `ptrace.h`, `reg.h`.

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

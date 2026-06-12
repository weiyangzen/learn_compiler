# Research: sources/linux/include/linux/kcov.h

## Purpose
`kcov.h` declares kernel coverage collection interfaces for fuzzing and sanitizer coverage instrumentation.

## Important APIs and Data Structures
With `CONFIG_KCOV`, `enum kcov_mode` tracks disabled, initialized, trace-PC, trace-CMP, and remote modes. APIs include task init/exit hooks, context-switch markers, remote coverage start/stop helpers, common/USB handle helpers, and sanitizer coverage callbacks such as `__sanitizer_cov_trace_pc()` and comparison tracing functions.

## Control Flow
Tasks are initialized with KCOV state, context switches set and clear `KCOV_IN_CTXSW`, and instrumented code records PCs or comparison operands into per-task or remote buffers. Remote helpers start coverage sections for work not directly executing in the owning task. Softirq USB helpers only act in softirq context and outside hard IRQ.

## Dependencies
The header depends on scheduler/task definitions and `uapi/linux/kcov.h` for handles and subsystem IDs. It also depends on interrupt context helpers for softirq gating.

## Integration Points
Syzkaller/fuzzing workflows, USB remote coverage, task lifecycle code, and compiler sanitizer coverage instrumentation use this API. Disabled KCOV builds compile all hooks to no-ops.

## Risks
Nested remote coverage in task context is explicitly limited, motivating the softirq-specific workaround. Context-switch marking must be correct to avoid recording coverage in invalid windows. Type width for 64-bit comparisons differs on 32-bit builds.

## Test/Build Signals
Build signals include `CONFIG_KCOV`, 32-bit, and 64-bit configurations. Runtime signals include KCOV selftests, fuzzing coverage collection, comparison operand recording, and remote coverage for common/USB handles.

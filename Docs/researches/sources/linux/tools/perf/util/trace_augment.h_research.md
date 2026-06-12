# Research: sources/linux/tools/perf/util/trace_augment.h

## Purpose
Declares augmented syscall BPF integration points and fallback stubs.

## Important APIs/Data Structures
- Primary symbols visible in this file: bpf_program, evlist, augmented_syscalls__prepare(), augmented_syscalls__create_bpf_output(), augmented_syscalls__setup_bpf_output(), augmented_syscalls__set_filter_pids(), augmented_syscalls__get_map_fds(), augmented_syscalls__cleanup(), augmented_syscalls__find_by_title().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Supported builds prepare augmented syscalls, create/setup BPF output, filter PIDs, expose map FDs/program handles, and clean up; unsupported builds return neutral errors or NULLs.

## Dependencies
- Direct includes observed in the file: <linux/compiler.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by perf trace syscall augmentation and BPF-output plumbing.

## Risks
Callers must handle fallback returns; map FD ordering and PID filter propagation are part of the implicit contract.

## Test/Build Signals
- Build with BPF skeleton support and without it; exercise augmented syscall tracing, PID filters, map FD retrieval, and cleanup.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_BPF_SKEL.

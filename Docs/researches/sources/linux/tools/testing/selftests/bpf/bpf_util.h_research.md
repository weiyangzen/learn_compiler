# Research: sources/linux/tools/testing/selftests/bpf/bpf_util.h

## Purpose
Supplies small utility macros and inline helpers shared by BPF selftest user-space code.

## Important APIs/data structures
Provides `bpf_num_possible_cpus()`, `sized_strscpy()`, `strscpy` wrappers, per-CPU value declaration/access macros, `sizeof_field`, `offsetofend`, `sys_gettid()`, and fallback `ENOTSUPP`.

## Control flow
CPU count calls `libbpf_num_possible_cpus()` and exits on failure. String copy copies up to `count - 1`, nul-terminates, and returns Linux-like `strscpy` status. `sys_gettid()` wraps `syscall(SYS_gettid)` and poisons direct `gettid`.

## Dependencies
Includes libc headers, `<bpf/libbpf.h>`, and `<linux/args.h>`.

## Integration points
Used by benchmarks and helpers needing CPU counts, safe string copy semantics, per-CPU test storage, and thread ids.

## Risks
`bpf_num_possible_cpus()` exits the process on error. The `gettid` poison can break code that tries to call libc `gettid` after including this header.

## Test/build signals
Build success across selftest utilities and correct CPU-count dependent allocations are the main signals.

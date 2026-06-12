# Research: sources/linux/samples/bpf/tracex5.bpf.c

## Purpose
- Seccomp tracing sample that counts syscall activity observed through `__seccomp_filter` and generated syscall-specific kprobe programs.

## Important APIs/Data Structures
- `PROG(F)` macro creates kprobe programs for selected syscall functions.
- `my_map` stores per-syscall counters keyed by syscall number or table index.
- `bpf_prog1()` attached to `__seccomp_filter` observes seccomp-filtered syscall paths.
- Generated `bpf_func_*` programs update map counters for individual syscall probes.

## Control Flow
- Each probe increments a counter in the shared map and returns 0.
- The seccomp probe provides broad coverage when the user program installs an accept-all seccomp filter.

## Dependencies
- Depends on kprobe support, seccomp being enabled, and architecture-specific syscall symbol availability.
- Uses BPF maps and trace helper macros from libbpf headers.

## Integration Points
- Loaded by `tracex5_user.c`, which installs seccomp and prints counter values.
- Map indexes are interpreted by the user program according to syscall numbering limits.

## Risks
- Syscall wrapper symbol names differ by architecture and kernel config.
- Seccomp and syscall tracing can be noisy and workload-dependent.

## Test/Build Signals
- Runtime signal is increasing counters after the user program performs syscalls.
- Build signal is successful expansion and verification of all generated probe sections.

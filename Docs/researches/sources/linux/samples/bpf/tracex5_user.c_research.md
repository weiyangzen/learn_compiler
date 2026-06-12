# Research: sources/linux/samples/bpf/tracex5_user.c

## Purpose
- User-space harness for the seccomp/syscall tracing sample that installs an accept-all seccomp filter and prints BPF syscall counters.

## Important APIs/Data Structures
- `install_accept_all_seccomp()` uses `prctl()` to enable a permissive seccomp filter.
- `MAX_ENTRIES` sets the syscall counter map scan range with an architecture-specific MIPS adjustment.
- `main()` loads/attaches the BPF object, triggers activity, reads counters, and prints non-zero entries.

## Control Flow
- The program loads and attaches tracing programs, installs seccomp, performs normal process activity, then scans the map.
- Only counters with non-zero values are printed.

## Dependencies
- Depends on libbpf, seccomp/filter headers, and kernel support for `prctl(PR_SET_SECCOMP)`.
- Requires the matching `tracex5.bpf.o` object and syscall symbols to attach.

## Integration Points
- Consumes the syscall counter map populated by `tracex5.bpf.c`.
- Pairs a user-generated seccomp workload with kernel tracing probes.

## Risks
- Seccomp setup can fail under containers or security policies.
- Syscall numbering and symbol availability are architecture-sensitive.

## Test/Build Signals
- Passing signal is successful seccomp installation and printed counters.
- Attach or seccomp errors result in diagnostics and non-zero exit.

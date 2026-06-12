# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/vmlinux.c

## Purpose
Checks that BPF programs built against `vmlinux.h` attach and fire across tracepoint, raw tracepoint, BTF tracepoint, kprobe, and fentry styles.

## Important APIs/Data Structures
Uses `test_vmlinux` skeleton, `struct test_vmlinux__bss`, `syscall(__NR_nanosleep)`, and BSS booleans `tp_called`, `raw_tp_called`, `tp_btf_called`, `kprobe_called`, and `fentry_called`.

## Control Flow
`test_vmlinux()` opens and loads the skeleton, attaches all programs, triggers nanosleep through `nsleep()`, then asserts every BSS call marker was set.

## Dependencies
Depends on `test_progs.h`, `time.h`, `test_vmlinux.skel.h`, and kernel tracing hooks for nanosleep.

## Integration Points
Integrates CO-RE/vmlinux-generated BPF programs with multiple attach mechanisms in one smoke test.

## Risks
Missing kernel BTF or unavailable attach points can prevent load/attach. If nanosleep does not hit every expected hook, markers remain false.

## Test/Build Signals
Success is skeleton load/attach plus all five BSS booleans becoming true after the nanosleep syscall.

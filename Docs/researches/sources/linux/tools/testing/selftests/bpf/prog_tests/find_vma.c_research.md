# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/find_vma.c

## Purpose
Tests BPF `find_vma` behavior from perf-event and kprobe contexts and verifies that verifier rejects programs attempting illegal writes through VMA or task pointers.

## Important APIs/Data Structures
Uses generated skeletons `find_vma`, `find_vma_fail1`, and `find_vma_fail2`; BSS/data fields `target_pid`, `addr`, `found_vm_exec`, `find_addr_ret`, `find_zero_ret`, and `d_iname`; `perf_event_open`; and `bpf_program__attach_perf_event()`.

## Control Flow
`serial_test_find_vma()` loads the main skeleton, sets the current PID and a function address, runs the perf-event path, then attaches the kprobe path and triggers it with `getpgid()`. It resets observed state between paths and finally confirms both fail skeletons cannot load.

## Dependencies
Requires perf software events, the BPF program skeletons, process VMA state for the current `test_progs` binary, and selftest assertion helpers.

## Integration Points
Connects BPF helper behavior with perf events, kprobes, process VMAs, dentry names, and verifier permission checks for pointer mutability.

## Risks
The perf-event path spins until BPF-side state changes and can skip or vary if perf support is unavailable. Return codes differ by context: NMI perf execution expects `-EBUSY` for zero lookup, while kprobe expects `-ENOENT`.

## Test/Build Signals
Expected signals are successful main skeleton load, observed executable VMA for `test_progs`, expected helper return codes, and load failures for both illegal-write skeletons.

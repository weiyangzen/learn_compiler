# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/bpf_testmod.c

## Purpose
This is the main BPF selftest kernel module. It exposes sysfs hooks, tracepoints, fentry targets, BPF kfuncs, struct_ops providers, iterator kfuncs, socket kfunc wrappers, and module BTF constructs used by many BPF verifier and runtime selftests.

## Important APIs/Data Structures
Key state includes per-CPU `bpf_testmod_ksym_percpu`, `bpf_testmod_test_struct_arg_result`, a protected global `struct socket *sock`, reference-counted `struct prog_test_ref_kfunc`, `struct bpf_testmod_ctx`, and registered struct_ops instances for `bpf_testmod_ops`, `bpf_testmod_ops2`, `bpf_testmod_ops3`, `bpf_testmod_st_ops`, and `bpf_testmod_multi_st_ops`. The file declares many `__bpf_kfunc` functions and registers them with BTF kfunc id sets and flags such as `KF_ACQUIRE`, `KF_RELEASE`, `KF_RET_NULL`, `KF_SLEEPABLE`, `KF_RCU`, `KF_DESTRUCTIVE`, and `KF_IMPLICIT_ARGS`.

## Control Flow
Sysfs reads through `bpf_testmod_test_read()` exercise struct and union argument functions, invalid pointer return cases, tracepoints, writable tracepoint behavior, fentry target functions, trampoline-count target, and stacktrace target, then return `-EIO` intentionally. Sysfs writes call the write tracepoint and also return `-EIO`. Module init registers common and program-type-specific kfunc sets, fmodret ids, all struct_ops types, destructor kfuncs, validates an external fentry target, creates sysfs files, registers optional x86 uprobes, and fills trampoline callback slots. Module exit waits for outstanding refcounted kfunc references, synchronizes IRQ/tasklet work, closes the global socket, removes sysfs files, and unregisters uprobes.

## Dependencies
The module depends on Linux BPF, BTF ids, error injection, sysfs, tracepoints, sockets, network namespaces, filters, RCU tasks trace, path/uprobe support on x86, and its local headers `bpf_testmod.h`, `bpf_testmod_kfunc.h`, and `bpf_testmod-events.h`.

## Integration Points
This file is a major kernel-side fixture for selftests. BPF programs call its kfuncs, attach to its fentry/fexit and tracepoint targets, register struct_ops maps against its providers, read/write its sysfs bin files, and use its BTF types to validate verifier rules.

## Risks
The module is intentionally broad and stateful. Global socket state is protected but must be explicitly closed. Refcounted objects must drain before unload. Struct_ops prologue/epilogue generation emits raw BPF instructions, so verifier and calling convention changes can break tests. Many functions intentionally return invalid pointers or errors; tests must distinguish expected failures from regressions.

## Test/Build Signals
Build success validates module BTF, tracepoint generation, and struct_ops/kfunc declarations. Runtime success is successful module insertion plus downstream BPF selftests attaching, loading, calling kfuncs, and observing expected errors or values. Kernel logs and sysfs behavior are key signals.

# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_syscall_macro.c

## Purpose
Implements a focused BPF selftest object with sections `ksyscall/prctl, ksyscall/splice, license`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `ksyscall/prctl`, `ksyscall/splice`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `BPF_KPROBE`, `BPF_KSYSCALL`; BPF_PROG-style wrappers: 3. Globals and knobs: `arg1`, `arg1_core`, `option_syscall`, `splice_fd_in`, `splice_off_in`, `splice_fd_out`, `splice_off_out`, `splice_len`, `splice_flags`, `_license`. Kernel/user visible structs or local type references: `pt_regs`. Helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_probe_read_kernel`.

## Control Flow
Syscall-section programs are invoked through `BPF_PROG_TEST_RUN` or the selftest loader, drive branch/jump-table patterns, and return values that validate compiler and verifier control-flow handling.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_core_read.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test_loader BTF decl-tag annotations.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
successful clang/libbpf build must preserve section names `ksyscall/prctl`, `ksyscall/splice`, `license`; BPF object compilation plus the matching selftest subcase is the practical signal.

# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_gotox.c

## Purpose
Implements a focused BPF selftest object with sections `.data, syscall, syscall, syscall, syscall`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `.data`, `syscall`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `adjust_insns`, `one_switch`, `one_switch_non_zero_sec_off`, `simple_test_other_sec`, `two_switches`, `big_jump_table`, `one_jump_two_maps`, `one_map_two_jumps`, `f0`, `f1`, `__static_global`, `use_static_global1`; plus 7 more; BPF_PROG-style wrappers: 0. Globals and knobs: `in_user`, `ret_user`, `pid`, `skip`, `some_var`, `_license`. Kernel/user visible structs or local type references: `simple_ctx`, `pt_regs`. Helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_jiffies64`.

## Control Flow
Syscall-section programs are invoked through `BPF_PROG_TEST_RUN` or the selftest loader, drive branch/jump-table patterns, and return values that validate compiler and verifier control-flow handling.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`, `bpf_misc.h`. Defined macros: `SKIP_TEST`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test_loader BTF decl-tag annotations.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
successful clang/libbpf build must preserve section names `.data`, `syscall`; BPF object compilation plus the matching selftest subcase is the practical signal.

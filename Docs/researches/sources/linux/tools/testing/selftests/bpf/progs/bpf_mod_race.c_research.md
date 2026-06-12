# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_mod_race.c

## Purpose
Implements a focused BPF selftest object with sections `fmod_ret.s/bpf_fentry_test1, fexit/do_init_module, fexit/btf_try_get_module, license`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `fmod_ret.s/bpf_fentry_test1`, `fexit/do_init_module`, `fexit/btf_try_get_module`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `check_thread_id`, `finit_module`; BPF_PROG-style wrappers: 3. Globals and knobs: `bpf_blocking`, `res_try_get_module`, `_license`. Kernel/user visible structs or local type references: `task_struct`, `module`, `btf`. Helper/kfunc calls observed: `bpf_copy_from_user`, `bpf_get_current_task_btf`, `bpf_prog_widen_race`.

## Control Flow
Execution enters through the declared BPF sections and flows through `check_thread_id`, `finit_module`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
successful clang/libbpf build must preserve section names `fmod_ret.s/bpf_fentry_test1`, `fexit/do_init_module`, `fexit/btf_try_get_module`, `license`; BPF object compilation plus the matching selftest subcase is the practical signal.

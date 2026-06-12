# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_loop_bench.c

## Purpose
Implements a focused BPF selftest object with sections `license`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `empty_callback`, `outer_loop`, `benchmark`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `nr_loops`, `hits`. Kernel/user visible structs or local type references: none declared in this file. Helper/kfunc calls observed: `bpf_loop`.

## Control Flow
Execution enters through the declared BPF sections and flows through `empty_callback`, `outer_loop`, `benchmark`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test_loader BTF decl-tag annotations.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`; BPF object compilation plus the matching selftest subcase is the practical signal.

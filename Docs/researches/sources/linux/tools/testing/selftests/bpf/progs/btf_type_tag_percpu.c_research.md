# Research: sources/linux/tools/testing/selftests/bpf/progs/btf_type_tag_percpu.c

## Purpose
Implements a focused BPF selftest object with sections `fentry/bpf_testmod_test_btf_type_tag_percpu_1, fentry/bpf_testmod_test_btf_type_tag_percpu_2, tp_btf/cgroup_mkdir, tp_btf/cgroup_mkdir, license`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `fentry/bpf_testmod_test_btf_type_tag_percpu_1`, `fentry/bpf_testmod_test_btf_type_tag_percpu_2`, `tp_btf/cgroup_mkdir`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 4. Globals and knobs: `g`, `_license`. Kernel/user visible structs or local type references: `bpf_testmod_btf_type_tag_1`, `bpf_testmod_btf_type_tag_2`, `cgroup`, `css_rstat_cpu`, `cgroup_subsys_state`. Helper/kfunc calls observed: `bpf_get_smp_processor_id`, `bpf_per_cpu_ptr`.

## Control Flow
Execution enters through the declared BPF sections and flows through none declared in this file. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
successful clang/libbpf build must preserve section names `fentry/bpf_testmod_test_btf_type_tag_percpu_1`, `fentry/bpf_testmod_test_btf_type_tag_percpu_2`, `tp_btf/cgroup_mkdir`, `license`; BPF object compilation plus the matching selftest subcase is the practical signal.

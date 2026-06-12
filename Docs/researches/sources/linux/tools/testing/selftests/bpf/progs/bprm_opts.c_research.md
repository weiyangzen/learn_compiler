# Research: sources/linux/tools/testing/selftests/bpf/progs/bprm_opts.c

## Purpose
Implements a focused BPF selftest object with sections `license, .maps, lsm/bprm_creds_for_exec`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `lsm/bprm_creds_for_exec`. Maps/data: `secure_exec_task_map` (BPF_MAP_TYPE_TASK_STORAGE, key int, value int). Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 1. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `linux_binprm`. Helper/kfunc calls observed: `bpf_bprm_opts_set`, `bpf_get_current_task_btf`, `bpf_task_storage_get`.

## Control Flow
Execution enters through the declared BPF sections and flows through none declared in this file. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `linux/bpf.h`, `errno.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `lsm/bprm_creds_for_exec`; BPF object compilation plus the matching selftest subcase is the practical signal.

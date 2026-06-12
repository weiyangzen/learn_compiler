# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_loop.c

## Purpose
Implements a focused BPF selftest object with sections `license, .maps`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `license`, `.maps`. Maps/data: `map1` (BPF_MAP_TYPE_HASH, key int, value int). Functions/callbacks: `callback`, `empty_callback`, `nested_callback2`, `nested_callback1`, `test_prog`, `prog_null_ctx`, `prog_invalid_flags`, `prog_nested_calls`, `callback_set_f0`, `callback_set_0f`, `prog_non_constant_callback`, `stack_check_inner_callback`; plus 4 more; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `nested_callback_nr_loops`, `stop_index`, `nr_loops`, `pid`, `callback_selector`, `nr_loops_returned`, `g_output`, `err`. Kernel/user visible structs or local type references: `callback_ctx`. Helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_loop`, `bpf_loop `, `bpf_map_lookup_elem`, `bpf_map_update_elem`.

## Control Flow
Execution enters through the declared BPF sections and flows through `callback`, `empty_callback`, `nested_callback2`, `nested_callback1`, `test_prog`, `prog_null_ctx`, `prog_invalid_flags`, `prog_nested_calls`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test_loader BTF decl-tag annotations.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`; BPF object compilation plus the matching selftest subcase is the practical signal.

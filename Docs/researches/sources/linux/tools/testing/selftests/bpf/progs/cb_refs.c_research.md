# Research: sources/linux/tools/testing/selftests/bpf/progs/cb_refs.c

## Purpose
Implements a focused BPF selftest object with sections `.maps, ?tc, ?tc, ?tc, ?tc`. The program is compiled into the selftests/progs corpus and loaded by a matching user-space test or generic test loader.

## Important APIs/Data Structures
Sections: `.maps`, `?tc`, `license`. Maps/data: `array_map` (BPF_MAP_TYPE_ARRAY, key int, value struct map_value). Functions/callbacks: `cb1`, `underflow_prog`, `cb2`, `leak_prog`, `cb`, `cb3`, `nested_cb`, `non_cb_transfer_ref`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `map_value`, `prog_test_ref_kfunc`. Helper/kfunc calls observed: `bpf_for_each_map_elem`, `bpf_kfunc_call_test_acquire`, `bpf_kfunc_call_test_release`, `bpf_kptr_xchg`, `bpf_map_lookup_elem`.

## Control Flow
Execution enters through the declared BPF sections and flows through `cb1`, `underflow_prog`, `cb2`, `leak_prog`, `cb`, `cb3`, `nested_cb`, `non_cb_transfer_ref`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `../test_kmods/bpf_testmod_kfunc.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Integrated through the selftests BPF build, libbpf skeleton generation, and either generic test_loader annotations or a dedicated user-space test that loads the object.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; reference/lifetime rules are strict and verifier regressions often appear as load-time failures

## Test/Build Signals
successful clang/libbpf build must preserve section names `.maps`, `?tc`, `license`; BPF object compilation plus the matching selftest subcase is the practical signal.

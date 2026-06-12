# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/struct_ops_autocreate.c

## Purpose
This file tests libbpf struct_ops map autocreation behavior. It covers failing full-object load on mismatched kernel BTF, disabling autocreate for incompatible maps, optional map creation, and autoload changes through struct_ops shadow variables.

## Important APIs/data structures
The test uses `struct_ops_autocreate` and `struct_ops_autocreate2` skeletons, `bpf_map__set_autocreate`, `bpf_map__autocreate`, `bpf_program__autoload`, `bpf_map__attach_struct_ops`, and libbpf log capture helpers. The BSS field `test_1_result` confirms that attached struct_ops callbacks ran.

## Control flow
`cant_load_full_object()` expects load failure and checks the libbpf log and `-ENOTSUP`. `can_load_partial_object()` disables the incompatible map, loads successfully, verifies autoload state, and attaches `testmod_1`. `optional_maps()` toggles autocreate state for required and optional maps and attaches an optional map. `autoload_and_shadow_vars()` rewires a struct_ops callback to `foo`, loads, verifies autoload switching, and attaches. The top-level test runs each as a subtest.

## Dependencies
Dependencies include libbpf struct_ops support, kernel `bpf_testmod` struct_ops definitions, generated skeletons, and libbpf log capture.

## Integration points
The file is a direct libbpf behavior regression test for generated skeleton struct_ops metadata and kernel BTF matching. It also integrates with `bpf_testmod` callbacks via `bpf_dummy_reg2()` side effects.

## Risks
Kernel BTF names and libbpf log strings are part of the assertion surface. Optional map behavior depends on skeleton metadata. Struct_ops callback triggering must happen when the map is attached.

## Test/build signals
Passing signals include expected full-object load failure, successful partial loads, correct autoload/autocreate flags, successful struct_ops attach, and `test_1_result == 42`.

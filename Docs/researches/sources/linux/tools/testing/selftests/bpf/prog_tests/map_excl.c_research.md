# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_excl.c

## Purpose
Validates exclusive map access rules, where a map can be restricted to one designated BPF program. It checks both allowed and denied load paths.

## Important APIs/data structures
Uses `map_excl.skel.h` and `bpf_map__set_exclusive_program()`. Programs are `should_have_access` and `should_not_have_access`, selected through autoload flags.

## Control flow
The allowed subtest marks `excl_map` exclusive to `should_have_access`, enables only that program, and expects skeleton load success. The denied subtest sets the same exclusive owner, enables only `should_not_have_access`, and expects load failure with `-EACCES`.

## Dependencies
Depends on libbpf support for exclusive maps and the generated skeleton.

## Integration points
Exercises verifier/libbpf access control for maps whose use is restricted to an explicit program.

## Risks
The test assumes the denied load returns exactly `-EACCES`. Changes in error mapping or exclusivity API semantics will require updates.

## Test/build signals
Passing signals are zero return for the allowed load and `-EACCES` for the denied load.

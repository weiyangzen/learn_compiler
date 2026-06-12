# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/recursive_attach.c

## Purpose
This test verifies that recursive tracing attachment chains beyond one level are rejected, even across load-only, attached, and detached lifecycle states.

## Important APIs/data structures
- `test_recursive_fentry_chain(bool attach, bool detach)` builds a two-level fentry chain using `fentry_recursive_target.skel.h` and `fentry_recursive.skel.h`.
- Uses `bpf_program__set_attach_target()` to retarget fentry programs to either the target program or the previous fentry program.
- Entry points/subtests exercise load-only, attach, and attach-then-detach variants.

## Control flow
The helper loads the target skeleton, then loops over two tracing skeletons. The first fentry program targets `target_skel->progs.test1` and should load successfully. Depending on parameters it may attach and detach. The second fentry program targets the first fentry program and is expected to fail load, proving recursive tracing attachment is blocked independent of current link attachment state.

## Dependencies
Requires generated fentry skeletons, kernel BTF/fentry support, libbpf attach-target APIs, and internal helper definitions from `bpf/libbpf_internal.h`.

## Integration points
This is a verifier/lifecycle test for tracing program attach targets. It uses BPF program fds from one skeleton as attach targets for another skeleton.

## Risks
Tracing program recursion rules are verifier-sensitive and may change. Proper cleanup of partially loaded/attached skeletons is important because later chain entries depend on earlier program fds.

## Test/build signals
Pass requires target and first fentry load success, optional attach/detach success in the relevant variants, and load failure for the second-level fentry program.

# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_value.c

## Purpose
This verifier fixture tests map value pointer behavior after lookup. It focuses on call-clobbered register state, unaligned value access, and whether adjusted map-value pointers survive stack spilling.

## Important APIs/Data Structures
The file defines `struct test_val` with an `index` and `foo[MAX_ENTRIES]`, plus `map_hash_48b`, a one-entry hash map keyed by `long long` and storing `struct test_val`. Programs use `bpf_map_lookup_elem` and verifier annotations for success, failure, unprivileged failure, and alignment flags.

## Control Flow
Each program creates a zero key on stack, calls `bpf_map_lookup_elem`, null-checks the returned pointer where needed, and performs map-value loads or stores. One case stores from a cleared call register to trigger `R1 !read_ok`; two cases exercise unaligned load/store ranges under `BPF_F_ANY_ALIGNMENT`; another spills an adjusted value pointer to stack and reloads it before use.

## Dependencies
It depends on `<linux/bpf.h>`, libbpf helpers, `bpf_misc.h`, `offsetof(struct test_val, foo)`, and the verifier's map-value bounds and alignment model.

## Integration Points
The tests are consumed by the BPF verifier selftest harness as socket programs. Their map definition is emitted into the object skeleton and used by the loader to validate map metadata and program relocation.

## Risks
The tests are intentionally close to verifier internals: register liveness, unprivileged pointer-leak reporting, and alignment diagnostics. Changes in map value size, struct layout, or helper clobber rules can change the expected verifier outcome.

## Test/Build Signals
Build should produce a BPF object with one map and four socket programs. Expected runtime signal is one rejected cleared-register store and successful privileged handling for the alignment/spill cases, with unprivileged runs rejecting pointer leaks as annotated.

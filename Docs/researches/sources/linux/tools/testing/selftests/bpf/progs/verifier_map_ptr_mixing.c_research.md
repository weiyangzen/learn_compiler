# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_map_ptr_mixing.c

## Purpose
This file verifies how the verifier handles branches and subprograms that produce different map pointer identities. It tests map pointer joins for helper calls and tail calls, including cases where mixed pointer types should be safe and cases where mixing must be rejected.

## Important APIs/Data Structures
The file declares an array map, hash map, array-of-maps `map_in_map`, and two program arrays `map_prog1_socket` and `map_prog2_socket` populated with auxiliary socket programs. It uses `bpf_map_lookup_elem`, `bpf_tail_call`, `struct __sk_buff.mark`, and `struct test_val`.

## Control Flow
Two TC tests branch into subprogram calls that return either hash, array, or map-in-map pointers, then use the joined result as the map argument to `bpf_map_lookup_elem`. The hash/array combination succeeds because lookup and subsequent value access remain valid. The array/map-in-map combination fails when a joined map pointer permits an unsupported write-oriented access. Socket tests branch between program-array pointers and issue tail calls; one mixes distinct program arrays while the other joins the same map pointer from both branches.

## Dependencies
The tests depend on verifier pointer-ID joining, map-type compatibility, helper argument validation, tail-call map restrictions, and privileged versus unprivileged policy around abusing map pointers.

## Integration Points
Auxiliary socket programs are embedded in program arrays through libbpf `__array(values, void (void))` declarations. The selftest harness uses their return values to verify successful tail-call selection where applicable.

## Risks
The core risk is overgeneralizing joined map pointer types. A too-permissive verifier could allow invalid helper use; a too-strict verifier could reject safe hash/array lookup joins. Tail-call behavior also depends on program-array initialization and unprivileged policy.

## Test/Build Signals
Expected signals are `__retval(1)` for compatible map lookup mixing, failure `only read from bpf_array is supported` for incompatible map-in-map mixing, privileged success with unprivileged `tail_call abusing map_ptr` for mixed tail-call maps, and full success for same-map tail-call joins.

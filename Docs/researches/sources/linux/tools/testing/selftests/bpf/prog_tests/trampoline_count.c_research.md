# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/trampoline_count.c

## Purpose
This file verifies enforcement of the kernel limit on the number of BPF trampoline links attached to a target.

## Important APIs/data structures
The main entry point is `test_trampoline_count()`. `struct inst` stores a `bpf_object` and its attached `bpf_link` for cleanup. `load_prog()` opens `test_trampoline_count.bpf.o`, loads it, and returns a named program. The test uses `get_bpf_max_tramp_links()`.

## Control flow
The test reads the max trampoline link count, allocates one extra `inst`, and attaches `bpf_max_tramp_links` programs in a round-robin of fentry, fmod_ret, and fexit program names. It then loads one extra fmod_ret program and expects attach to fail with `-E2BIG` and a NULL pointer. Finally it triggers the module read path and cleans up all links/objects.

## Dependencies
Dependencies include `test_trampoline_count.bpf.o`, libbpf object/link APIs, kernel trampoline support, `get_bpf_max_tramp_links()`, and the BPF test module trigger.

## Integration points
The file bridges the selftest runner to a raw BPF object rather than a generated skeleton. It directly validates the kernel/user API error exposed when trampoline capacity is exceeded.

## Risks
Cleanup starts from the current loop index, so changes to loop control can affect resource release. If the max link sysctl/helper returns an unexpected value, the test may allocate too little or fail early. The expected error code `-E2BIG` is part of the contract being tested.

## Test/build signals
Pass requires a positive max link count, successful attachment up to that limit, failed extra attach with `-E2BIG` and NULL link pointer, and successful module trigger.

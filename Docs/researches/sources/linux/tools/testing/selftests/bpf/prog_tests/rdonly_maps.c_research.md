# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/rdonly_maps.c

## Purpose
This test validates verifier/runtime handling of read-only map data in loop scenarios by checking expected iteration counts and sums.

## Important APIs/data structures
- Local `struct bss` mirrors BPF `.bss` fields `did_run`, `iters`, and `sum`.
- `struct rdonly_map_subtest` maps subtest name to BPF program name and expected outputs.
- Subtests cover `skip_loop`, `part_loop`, and `full_loop` in `test_rdonly_maps.bpf.o`.

## Control flow
The object is opened and loaded, the `.bss` map is found, and each subtest resets BSS to zero, attaches the selected program to raw tracepoint `sys_enter`, triggers it with `usleep(1)`, destroys the link, reads BSS, and checks that the program ran with expected iteration and sum values.

## Dependencies
Requires compiled BPF object, raw tracepoint attach support, and access to the `.bss` map.

## Integration points
The harness uses direct object APIs and BSS map lookup/update rather than a skeleton. It validates BPF program effects through the shared `.bss` map.

## Risks
The trigger is indirect and timing-based. Expected loop counts/sums are fixed to BPF-side read-only map contents and loop logic.

## Test/build signals
Pass requires object load, `.bss` map discovery, attach success for each program, `did_run != 0`, and exact expected `iters`/`sum` for all subtests.

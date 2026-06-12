# Research: sources/linux/tools/testing/selftests/sched_ext/create_dsq.c

## Purpose
Loads and attaches the `create_dsq` scheduler to validate BPF-side DSQ create/destroy behavior.

## Important APIs/Data Structures
Uses generated `create_dsq.bpf.skel.h`, `create_dsq__open/load/destroy()`, `bpf_map__attach_struct_ops()`, `bpf_link__destroy()`, and `struct scx_test`.

## Control Flow
Setup opens and loads the skeleton. Run attaches `create_dsq_ops`, then immediately destroys the link if attach succeeds. Cleanup frees the skeleton.

## Dependencies
Depends on libbpf, sched_ext common user headers, `scx_test.h`, and the BPF skeleton.

## Integration Points
Registered as the `create_dsq` runner testcase.

## Risks
Because the run is short, it mainly validates init and any task lifecycle callbacks triggered during attach rather than sustained scheduling.

## Test/Build Signals
Pass is successful skeleton load and struct_ops attach; failure returns `SCX_TEST_FAIL` with an SCX error message.

# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fexit_test.c

## Purpose
Validates fexit tracing program return/argument observation, including a many-arguments variant.

## Important APIs/data structures
Uses `fexit_test.lskel.h` and `fexit_many_args.skel.h`. `fexit_test_common` encapsulates shared light-skeleton load/attach/trigger/assert logic.

## Control flow
The main entry runs a standard fexit test and a many-arguments test. Each loads the skeleton, attaches fexit programs, triggers target functions, validates BPF-side counters and captured values, then destroys the skeleton.

## Dependencies
Requires fexit support, BTF target metadata, light-skeleton support for the main test, and generated many-args skeleton.

## Integration points
Checks fexit trampoline argument passing from target functions into BPF programs.

## Risks
Argument layout expectations are sensitive to target signature and architecture ABI.

## Test/build signals
Success is expected counters and captured argument/return values for both standard and many-args paths.

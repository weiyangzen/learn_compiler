# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/helper_restricted.c

## Purpose
Confirms that a collection of BPF programs using restricted helpers is rejected by the verifier when those programs are enabled for load.

## Important APIs/Data Structures
Uses `test_helper_restricted.skel.h`, the skeleton metadata arrays `skeleton->prog_cnt` and `skeleton->progs`, `bpf_program__set_autoload()`, and `test_helper_restricted__load()`.

## Control Flow
The test repeatedly opens the skeleton, enables autoload for all programs, attempts load, asserts the load fails, destroys the skeleton, and loops based on the skeleton program count.

## Dependencies
Requires generated skeleton and verifier helper restrictions encoded by the BPF programs.

## Integration Points
Exercises libbpf skeleton program enumeration and verifier rejection for invalid helper usage.

## Risks
The loop structure increments `prog_i` but currently enables all programs each iteration, so the effective coverage relies on aggregate load failure rather than one-program-at-a-time isolation.

## Test/Build Signals
Passing signal is `test_helper_restricted__load()` returning an error for the enabled program set without crashing skeleton open/destroy.

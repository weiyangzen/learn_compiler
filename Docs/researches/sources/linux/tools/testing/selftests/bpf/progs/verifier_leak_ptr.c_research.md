# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_leak_ptr.c

## Purpose
This file tests pointer leak prevention into context memory and map values. It distinguishes privileged behavior from stricter unprivileged rejection paths.

## Important APIs/Data Structures
It defines a small hash map `map_hash_8b` and four naked socket programs. The tests manipulate pointer registers, stack/frame pointers, ctx pointers, and map-value pointers, including atomic store attempts.

## Control Flow
Two tests attempt atomic stores of pointer values into ctx memory and expect privileged rejection for atomic ctx stores plus unprivileged pointer leak messages. A third writes a pointer into ctx in a way accepted for privileged loading but rejected unprivileged. The map-value test looks up a map element and stores a pointer into it, again relying on privilege-dependent leak policy.

## Dependencies
It depends on verifier pointer leak checks, atomic store validation, map lookup semantics, and unprivileged verifier restrictions. `bpf_misc.h` provides assembly and expected outcome annotations.

## Integration Points
The selftest harness validates both privileged and unprivileged outcomes using `__failure_unpriv` and `__msg_unpriv`. The map definition provides a valid destination so leak policy is the intended focus.

## Risks
Pointer leak policy is security-sensitive and differs by privilege level. Changes to atomic store wording or unprivileged rejection ordering can affect exact expected diagnostics.

## Test/Build Signals
Expected signals are privileged rejection for atomic ctx stores, privileged success for selected non-atomic pointer stores, and unprivileged rejection whenever a pointer address could be leaked into ctx or map memory.

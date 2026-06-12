# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_reg_equal.c

## Purpose
This file tests equality reasoning between 64-bit registers and their 32-bit subregisters. It verifies that a `w` register comparison can imply full-register equality only when the upper 32 bits are known zero.

## Important APIs/Data Structures
The source uses two naked socket programs and calls `bpf_ktime_get_ns` to produce a scalar with unknown upper bits. There are no maps or external data structures.

## Control Flow
The success case obtains a timestamp-like scalar, constrains or clears the upper 32 bits, and then uses a `w`-register equality relation in a way the verifier accepts. The negative case compares lower 32-bit values while upper bits remain unknown, then reaches a read of an uninitialized register, expecting verifier rejection.

## Dependencies
The test depends on verifier register-range and known-zero tracking across 32-bit ALU operations, helper return-value modeling, and read-before-write detection.

## Integration Points
It integrates as a socket verifier fixture with direct expected pass/fail annotations.

## Risks
This is a very narrow inference test. Changing the helper or ALU sequence can accidentally make the upper bits known or unknown differently, invalidating the intended distinction.

## Test/Build Signals
The first program should load successfully. The second should fail with `R1 !read_ok`, proving the verifier did not incorrectly infer full 64-bit equality from a lower-32 comparison.

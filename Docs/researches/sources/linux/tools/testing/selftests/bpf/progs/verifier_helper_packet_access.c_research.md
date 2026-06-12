# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_helper_packet_access.c

## Purpose
This file tests helper calls that read packet memory. It verifies packet pointer range proofs for XDP and classifier programs, including variable offsets, subprogram propagation, unsuitable helper arguments, and using `data_end` as input.

## Important APIs/Data Structures
It defines a small hash map used by some test paths and contains naked `SEC("xdp")` and classifier-style programs. The tests primarily pass packet pointers and lengths to helpers that require readable memory.

## Control Flow
Programs derive packet pointers from ctx `data`, optionally add variable offsets, compare against `data_end`, and then call helpers. Valid paths prove a sufficient byte range before the helper call; invalid paths skip checks, prove too short a range, use the wrong register, or pass a pointer not accepted by the helper signature.

## Dependencies
It depends on XDP and tc packet context metadata, verifier packet range tracking, helper argument metadata, and subprogram state tracking. `bpf_misc.h` supplies assembly and expected-result annotations.

## Integration Points
The harness validates a mixture of success and failure messages around invalid packet access. The file bridges direct packet range analysis with helper memory argument checking.

## Risks
Packet range precision, especially through variable addition and subprogram calls, can change expected outcomes. Helper prototype changes can also reclassify accepted or unsuitable packet pointers.

## Test/Build Signals
Passing signals include accepted helper calls after correct range checks and verifier rejections for unchecked, too-short, wrong-register, or `data_end`-based memory arguments.

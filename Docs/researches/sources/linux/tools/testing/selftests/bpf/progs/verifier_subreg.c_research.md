# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_subreg.c

## Purpose
This file validates 32-bit subregister semantics in the verifier and runtime. It checks zero extension for 32-bit ALU operations, sign extension for arithmetic right shifts, endian conversions, narrow loads, boundary shift values, and precision/bounds behavior for unknown shift counts.

## Important APIs/Data Structures
The suite is a collection of `SEC("socket")` naked assembly programs. It uses macros from `bpf_misc.h` to annotate expected success, unprivileged success, return values, log levels, and detailed scalar-range messages. It covers ALU ops including add, sub, mul, div, mod, or, and, xor, lsh, rsh, arsh, neg, mov, endian conversion, and byte/half/word loads.

## Control Flow
Most tests set a 64-bit register to a value with high bits, perform a 32-bit operation through `w` registers, and verify that the upper 32 bits are cleared by returning `0` or a known value. Sign-extension tests mask or subtract to create positive, negative, or mixed 32-bit ranges, shift left by 32, then arithmetic-shift right and assert verifier range logs. Later tests exercise `arsh`/`and`/`or` patterns, immediate and register shift edge cases such as shift by 31 or 63, and unknown shift bounds that must remain precise enough to return expected values.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. It depends on verifier range reporting for subregisters, JIT/interpreter consistency for ALU32 behavior, and unprivileged acceptance of ordinary socket-filter arithmetic.

## Integration Points
It integrates with verifier scalar range analysis, tnum tracking, ALU32 zero-extension handling, sign-extension modeling, and narrow-load typing. It also checks that the runtime result of ALU32 shifts matches verifier assumptions.

## Risks
Subregister handling is a common source of verifier/JIT mismatches because the verifier must model both 32-bit and 64-bit views of a register. Log assertions for signed ranges are brittle but valuable for catching silent precision loss. Edge shift counts and unknown bounds should be preserved when refactoring ALU analysis.

## Test/Build Signals
Passing signals include successful privileged and unprivileged loads for most arithmetic tests, exact return values such as `42` or `1` for runtime cases, and range-log messages showing expected signed and unsigned bounds after sign extension.

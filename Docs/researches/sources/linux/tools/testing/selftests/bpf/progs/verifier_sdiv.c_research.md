# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_sdiv.c

## Purpose
This file validates signed BPF division and modulo instructions (`s/=` and `s%=`) for 32-bit and 64-bit operands. It covers immediate and register divisors, negative operands, zero divisors, signed overflow cases such as `INT_MIN / -1` and `LLONG_MIN / -1`, and expected x86-64 translated instruction sequences.

## Important APIs/Data Structures
The important interface is the CPUv4 signed division/modulo instruction set as emitted through naked inline assembly. The file uses `INT_MIN` and `LLONG_MIN`, `__retval`, `__success_unpriv`, `__arch_x86_64`, and `__xlated` assertions. Compilation is gated by architecture and `__clang_major__ >= 18`; otherwise a dummy socket test is emitted.

## Control Flow
Most tests initialize `w0`/`r0` and an optional divisor register, perform signed division or signed modulo, then exit with the computed value. Zero-divisor tests confirm defined BPF behavior: signed division by zero yields zero while signed modulo by zero preserves the dividend. Overflow tests copy the dividend, perform the operation, and compare the result against the original or expected value. x86-64-specific tests assert the verifier/JIT translation inserts guard code for divisor `-1` and zero-sensitive paths.

## Dependencies
The file depends on `<linux/bpf.h>`, `<limits.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. It depends on Clang support for signed BPF ALU operations and on target architectures whose JIT/interpreter support CPUv4 instructions.

## Integration Points
It integrates with verifier selftests through socket programs and with architecture-specific translation checks through `__xlated` annotations. The dummy fallback keeps the selftest object buildable when the compiler or target architecture cannot emit these instructions.

## Risks
The architecture/compiler preprocessor gate is a key maintenance risk: adding or removing CPUv4 support requires updating the condition. x86-64 `__xlated` strings are brittle if the verifier rewrite changes without changing semantics. Signed overflow and zero-divisor behavior must stay consistent across interpreter and JIT implementations.

## Test/Build Signals
Passing signals include exact return values for positive/negative quotient and remainder cases, successful unprivileged loading for ordinary arithmetic cases, and matching x86-64 translated instruction text for overflow guards. On unsupported builds, the expected signal is the dummy test loading successfully.

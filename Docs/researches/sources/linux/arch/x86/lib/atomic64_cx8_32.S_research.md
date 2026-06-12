# Research: sources/linux/arch/x86/lib/atomic64_cx8_32.S

## Purpose
Implements 64-bit atomic operations for 32-bit x86 CPUs with `cmpxchg8b`, using compare-exchange retry loops instead of the interrupt-disabled fallback used on older processors.

## Important APIs/Data Structures
- Exports backend routines such as `atomic64_read_cx8`, `atomic64_set_cx8`, `atomic64_xchg_cx8`, `atomic64_{add,sub,inc,dec}_return_cx8`, `atomic64_dec_if_positive_cx8`, `atomic64_add_unless_cx8`, and `atomic64_inc_not_zero_cx8`.
- Macros `read64`, `read64_nonatomic`, `addsub_return`, and `incdec_return` factor the common retry-loop patterns.

## Control Flow
- Readers and setters load the current 64-bit value into `%eax:%edx`, then use `cmpxchg8b` to validate or commit.
- Arithmetic helpers snapshot the current value, compute a candidate result in registers, and retry until `cmpxchg8b` succeeds.
- Conditional helpers bail out or return failure without storing when the guard condition (`unless`, `not_zero`, positive-after-decrement) is not met.

## Dependencies
- Includes `linux/linkage.h` and `asm/alternative.h`.
- Depends on CPU support for `cmpxchg8b` and the generic atomic64 caller ABI.

## Integration Points
- Built for all 32-bit x86 builds as the primary atomic64 backend.
- Generic atomic64 code selects these routines through naming conventions established by the x86 atomic headers.

## Risks
- Retry-loop assembly is sensitive to register preservation and calling convention details.
- `read64_nonatomic` front-loads some reads before the locked compare-exchange, so correctness depends on the retry path rather than the first snapshot.
- Miscompilation or ABI drift would likely surface as subtle atomic corruption rather than immediate crashes.

## Test/Build Signals
- Enabled from `arch/x86/lib/Makefile` on 32-bit builds.
- Successful linkage and atomic64 runtime tests on CX8-capable CPUs are the relevant validation signals.

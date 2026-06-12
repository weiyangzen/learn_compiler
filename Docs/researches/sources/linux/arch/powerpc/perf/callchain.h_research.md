# Research: sources/linux/arch/powerpc/perf/callchain.h

## Purpose
Declares PowerPC perf user-callchain entry points and supplies a small set of shared stack-validation helpers used by both 32-bit and 64-bit user unwinders.

## Important APIs/data structures
- `perf_callchain_user_64()` and `perf_callchain_user_32()`: width-specific user stack walkers.
- `invalid_user_sp()`: rejects null, misaligned, or top-of-address-space-invalid user stack pointers, with rules that differ for 32-bit and 64-bit tasks.
- `__read_user_stack()`: safe stack-memory reader that validates bounds/alignment and then uses `copy_from_user_nofault()`.

## Control flow
- Callers first select the appropriate user walker.
- Both walkers use `invalid_user_sp()` to gate unwinding and `__read_user_stack()` to read candidate stack slots without faulting.
- On PPC32 the helper comment documents why no page-table fallback is required in interrupt context.

## Dependencies
- Depends on task mode checks such as `is_32bit_task()`, `STACK_TOP`, `TASK_SIZE`, and `copy_from_user_nofault()`.
- Included by `callchain.c`, `callchain_32.c`, and `callchain_64.c`.

## Integration points
- This header is the common contract for the PowerPC perf callchain implementation split across multiple translation units.
- Its helpers encapsulate user-address validation policy so the 32-bit and 64-bit walkers can share safety assumptions.

## Risks
- Bounds and alignment logic here directly controls whether user unwinding stops early or attempts dangerous reads.
- Any mismatch between `invalid_user_sp()` rules and actual ABI/user stack conventions can produce false negatives or unsafe traversal.

## Test/build signals
- Small header-only helpers mean breakage tends to surface through runtime callchain failures rather than link errors.
- It is a central include for both user-callchain implementations, so regressions would fan out broadly across PowerPC perf sampling.

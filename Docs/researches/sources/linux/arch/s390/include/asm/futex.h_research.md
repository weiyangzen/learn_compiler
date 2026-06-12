# Research: sources/linux/arch/s390/include/asm/futex.h

## Purpose
Implements s390 futex atomic user-memory operations using compare-and-swap loops with uaccess fault recovery and sanitizer instrumentation.

## Important APIs/data structures
The main interfaces are `arch_futex_atomic_op_inuser()` and `futex_atomic_cmpxchg_inatomic()`. The macro `FUTEX_OP_FUNC` generates per-operation helpers for set/add/or/and/xor.

## Control flow
Each operation enables SACF user access, performs a `l` plus `cs` retry loop against the user word, and uses exception-table fixups to convert faults into error returns before restoring the access state. The dispatcher selects the correct generated helper based on the generic futex opcode.

## Dependencies
Depends on `linux/instrumented.h`, `linux/uaccess.h`, `linux/futex.h`, `asm/mmu_context.h`, `asm/asm-extable.h`, and `asm/errno.h`. KMSAN-aware inline attributes ensure sanitizers understand the user-memory transfer pattern.

## Integration points
Called by the generic futex core for s390 atomic operations against user addresses. It also depends on the s390 uaccess model and exception-table machinery to make faulting user accesses recoverable.

## Risks
This code sits on a very sensitive boundary between atomicity, user access, and fault handling. A bad retry loop, missed access-state restoration, or wrong exception-table site would create hangs, leaks of privileged access state, or broken futex semantics under faulting user mappings.

## Test/build signals
Strong signals are futex syscall stress under invalid and contended user mappings, plus sanitizer-enabled builds that exercise the KMSAN/uaccess annotations. The header has no standalone tests and relies on futex core coverage.

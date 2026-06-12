# Research: sources/linux/arch/s390/include/asm/hardirq.h

## Purpose
Provides the small s390-specific hardirq glue needed by the generic IRQ core, mainly by anchoring softirq pending state in lowcore.

## Important APIs/data structures
Defines `local_softirq_pending()`, `set_softirq_pending()`, `or_softirq_pending()`, the arch markers `__ARCH_IRQ_STAT` and `__ARCH_IRQ_EXIT_IRQS_DISABLED`, and `ack_bad_irq()`.

## Control flow
Softirq helpers directly read or write `get_lowcore()->softirq_pending`, so interrupt-exit code can inspect or accumulate pending work without extra indirection. Unexpected IRQ vectors are reported through `ack_bad_irq()`.

## Dependencies
Depends only on `asm/lowcore.h`, reflecting that s390 keeps per-CPU interrupt bookkeeping in the lowcore page instead of a separate per-CPU variable.

## Integration points
Used by generic hardirq/softirq code and by interrupt entry/exit paths that need fast access to pending softirq bits. It complements the arch IRQ accounting structures declared in `asm/irq.h`.

## Risks
Any corruption of lowcore layout or misuse of `softirq_pending` semantics would break core interrupt processing globally. Because the API is just macros, there is no type or locking abstraction to catch mistakes.

## Test/build signals
Signals come from successful interrupt/softirq processing on s390 kernels, especially under heavy interrupt load. The header’s small surface means regressions would usually show up as broad IRQ instability rather than a targeted unit-test failure.

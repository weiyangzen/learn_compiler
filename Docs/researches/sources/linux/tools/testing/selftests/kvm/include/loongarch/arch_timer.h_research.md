# Research: sources/linux/tools/testing/selftests/kvm/include/loongarch/arch_timer.h

## Purpose
Defines LoongArch guest timer helpers for KVM timer selftests.

## Important APIs/data structures
`TIMER_FREQ`, conversion macros `msec_to_cycles()`, `usec_to_cycles()`, `cycles_to_usec()`, and inline helpers `timer_get_cycles()`, `timer_get_cfg()`, `timer_get_val()`, `disable_timer()`, `timer_irq_enable()`, `timer_irq_disable()`, `timer_set_next_cmp_ms()`, `__delay()`, and `udelay()`.

## Control flow
Guest code reads constant time with `rdtime.d`, programs `LOONGARCH_CSR_TCFG`, enables timer interrupt bits in `ECFG`, and busy-waits using `cpu_relax()`.

## Dependencies
Includes LoongArch `processor.h` for CSR accessors and interrupt bit definitions.

## Integration points
Supports shared timer tests through `timer_test.h`-style guest code on LoongArch.

## Risks
The fixed 100 MHz frequency assumption is architectural for this helper; mismatches produce wrong delay and compare windows. Periodic/nonperiodic flag selection affects interrupt cadence.

## Test/build signals
Requires LoongArch assembler support for `rdtime.d` and CSR instructions; timer tests validate interrupt and delay behavior.

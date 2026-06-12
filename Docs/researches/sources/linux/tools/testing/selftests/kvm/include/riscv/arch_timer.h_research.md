# Research: sources/linux/tools/testing/selftests/kvm/include/riscv/arch_timer.h

## Purpose
Defines RISC-V supervisor timer helpers for KVM selftests using the Sstc timer path.

## Important APIs/data structures
Static `timer_freq`, conversion macros, `timer_get_cycles()`, `timer_set_cmp()`, `timer_get_cmp()`, `timer_irq_enable()`, `timer_irq_disable()`, `timer_set_next_cmp_ms()`, `__delay()`, and `udelay()`.

## Control flow
Guest code reads `CSR_TIME`, programs `CSR_STIMECMP`, toggles `IE_TIE` in `CSR_SIE`, and busy-waits by polling time.

## Dependencies
Includes RISC-V CSR and VDSO processor headers for CSR access and `cpu_relax()`.

## Integration points
Supports common timer tests on RISC-V and depends on external setup of `timer_freq`.

## Risks
A zero or wrong `timer_freq` breaks delay and compare calculations. Sstc CSR access requires host/KVM exposure.

## Test/build signals
Compile validates CSR constants; runtime timer tests validate compare interrupts and time conversion.

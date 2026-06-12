# Research: sources/linux/tools/testing/selftests/kvm/riscv/arch_timer.c

## Purpose
Implements RISC-V architecture-specific timer test hooks for the shared KVM timer framework, validating SSTC timer interrupt delivery through `vstimecmp`.

## Important APIs/Data Structures
- `timer_irq` is set to supervisor timer IRQ.
- `guest_irq_handler()` validates the interrupt cause, disables timer IRQs, checks current cycles against compare value, and increments per-vCPU iteration count.
- `guest_run()` repeatedly arms the next compare value, enables timer IRQs, delays for period plus margin, and verifies the interrupt count.
- `guest_code()` initializes interrupt state, runs the timer loop, and reports done.
- `test_vm_create()` creates vCPUs, requires SSTC ISA extension, installs vector/interrupt handlers, initializes vector tables, syncs timer frequency and test args.
- `test_vm_cleanup()` frees the VM.

## Control Flow
The host creates the VM and verifies the first vCPU exposes `KVM_RISCV_ISA_EXT_SSTC`. Guest code disables timer IRQ, enables local IRQ handling, and loops through configured timer periods. Each iteration writes the next compare time, records the current cycle count, enables timer IRQ, waits long enough, and asserts the interrupt handler incremented the count.

## Dependencies
Includes RISC-V arch timer, KVM utility, processor, generic timer test, and ucall headers. Uses RISC-V vector-table helpers, interrupt handler installation, vCPU register access for timer frequency, and shared timer globals.

## Integration Points
This file is the RISC-V backend for the common timer test harness. It integrates guest interrupt handling with KVM-exposed SSTC capability checks.

## Risks
Requires SSTC extension support; otherwise the test is skipped. Timer assertions depend on scheduling latency and the configured error margin. The handler assumes the interrupt cause matches the configured timer IRQ.

## Test/Build Signals
Skip signal is missing SSTC. Pass signal is guest `GUEST_DONE`; failures report missed timer interrupts or cycle/compare inconsistencies.

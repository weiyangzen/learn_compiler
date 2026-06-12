# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_atomic.c

## Purpose
Provides reusable selftest phases that execute code under increasingly atomic kernel contexts: preemption disabled, softirq disabled, and hardirq disabled.

## Important APIs/Data Structures
- `igt_atomic_phases[]`: exported table of named `igt_atomic_section` entries.
- Local begin/end functions wrap `preempt_disable/enable`, `local_bh_disable/enable`, and `local_irq_disable/enable`.

## Control Flow
There is no dispatcher in this file. Consumers iterate `igt_atomic_phases`, call `critical_section_begin()`, run their target operation, then call `critical_section_end()`. A sentinel empty entry terminates the table.

## Dependencies
Depends on Linux preemption, bottom-half, and IRQ flag APIs plus the declaration in `igt_atomic.h`.

## Integration Points
Shared helper for selftests that need to prove behavior is safe in non-sleepable or interrupt-disabled sections.

## Risks
Consumers must always pair begin/end calls, even on errors. Code run inside these phases must not sleep, take blocking locks, or call APIs that require IRQs/preemption to be enabled.

## Test/Build Signals
Build failures indicate header/API mismatch. Runtime lockdep, might-sleep, or IRQ state warnings in consumers point to misuse of the phases.

# Research: sources/linux/arch/mips/kernel/smp-up.c

## Purpose
- Supplies a degenerate `plat_smp_ops` implementation for uniprocessor systems built with SMP-shaped interfaces.
- Ensures generic SMP call sites still have a platform ops table even when only CPU0 exists.

## Important APIs/Data Structures
- `up_send_ipi_single()` and `up_send_ipi_mask()` panic if called, making accidental IPI use obvious.
- `up_boot_secondary()`, `up_smp_setup()`, and `up_prepare_cpus()` are no-op stubs.
- `const struct plat_smp_ops up_smp_ops` publishes the UP implementation.

## Control Flow
- Generic SMP code may register this ops table and continue through common initialization.
- Any attempt to send an IPI on a UP system triggers an immediate panic.
- Hotplug stubs reject CPU disable or assert if a CPU death path is somehow entered.

## Dependencies
- Depends only on minimal kernel and scheduler definitions plus the generic `plat_smp_ops` contract.

## Integration Points
- Used as the fallback platform ops implementation when no real SMP backend is active.
- Provides a compatibility surface for generic MIPS SMP code without actual multiprocessor behavior.

## Risks
- Panic-on-IPI is intentional, but it means misconfigured platforms fail hard rather than degrade gracefully.
- The existence of no-op secondary boot callbacks can mask configuration mistakes until runtime.

## Test/Build Signals
- Build signal is the presence of `up_smp_ops`.
- Runtime validation is simple: uniprocessor boot works and any erroneous SMP path fails loudly.

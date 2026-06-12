# Research: sources/linux/tools/testing/selftests/kvm/include/loongarch/pmu.h

## Purpose
Defines LoongArch PMU registers, event codes, thresholds, and interrupt toggles for KVM PMU selftests.

## Important APIs/data structures
CPUCFG6 PMU capability fields, `LOONGARCH_CSR_PERFCTRL*` and `PERFCNTR*` register numbers, event IDs for cycles/instructions/branches, expected bounds constants, `PMU_OVERFLOW`, and `pmu_irq_enable()`/`pmu_irq_disable()`.

## Control flow
Guest tests configure performance counters through CSR writes, enable PMU interrupts through `ECFG`, execute workloads, then inspect counts or overflow state.

## Dependencies
Includes `processor.h` for `csr_read()`, `csr_write()`, `BIT`, and interrupt bit definitions.

## Integration points
Used by LoongArch KVM PMU tests to share register names and expected workload sizing.

## Risks
Event names and counter fields must track architecture and kernel PMU exposure. Count thresholds are heuristic and may fail under virtualization overhead if too strict.

## Test/build signals
Requires LoongArch CSR assembler support; runtime PMU tests show whether KVM exposes counters and interrupt behavior.

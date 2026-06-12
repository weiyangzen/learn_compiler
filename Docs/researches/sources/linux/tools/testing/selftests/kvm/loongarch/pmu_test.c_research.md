# Research: sources/linux/tools/testing/selftests/kvm/loongarch/pmu_test.c

## Purpose
Tests LoongArch KVM PMU support for basic hardware event counting and PMU overflow interrupt delivery.

## Important APIs/Data Structures
- `has_pmu_support()` reads `LOONGARCH_CPUCFG6` to verify PMU presence and at least one counter.
- `dump_pmu_caps()` prints PMU presence, number of counters, and counter width.
- `guest_pmu_base_test()` configures four counters for cycles, instructions retired, branch instructions, and branch misses, then asserts expected counts.
- `guest_irq_handler()` validates `INT_PMI`, disables PMU IRQ, and increments `pmu_irq_count`.
- `guest_pmu_interrupt_test()` programs counter 0 near overflow and expects one interrupt.
- `main()` creates the VM, installs the interrupt handler, checks VM PMU device attribute support, runs the vCPU, and handles ucalls.

## Control Flow
The host first skips if hardware PMU support is absent, prints capability details, creates a LoongArch VM/vCPU, initializes descriptor tables and PMU interrupt handling, then checks `KVM_LOONGARCH_VM_FEAT_PMU`. Guest code runs base counter validation, enables PMU/local IRQs, runs overflow interrupt validation, and sends `UCALL_DONE`. The host loop prints guest messages and treats aborts or unexpected exits as failure.

## Dependencies
Includes KVM utility, LoongArch PMU definitions, and LoongArch processor helpers. Uses CPUCFG/CSR accessors, KVM device attributes, ucall handling, and LoongArch vCPU setup.

## Integration Points
Exercises LoongArch architecture support in the common KVM selftest VM and ucall infrastructure. It integrates guest PMU CSR programming with host KVM capability discovery.

## Risks
Event count thresholds are workload and implementation sensitive. The test asserts exactly four counters through `pmnum == 3`, so it may fail on valid configurations with a different exposed counter count. PMU interrupt delivery depends on VM PMU feature enablement.

## Test/Build Signals
Skip signal is absent host PMU or disabled VM PMU feature. Pass signal is `UCALL_DONE` and "PMU test PASSED"; failure signal is guest abort or unexpected exit.

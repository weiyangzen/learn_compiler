# Research: sources/linux/arch/Kconfig

## Purpose
Architecture-common Kconfig library that defines cross-architecture capability symbols, security options, memory-layout knobs, toolchain features, and unwind-related selections.

## Important APIs/Data Structures
- configuration symbols: ARCH_CONFIGURES_CPU_MITIGATIONS, CPU_MITIGATIONS, ARCH_HAS_DMA_OPS, ARCH_HAS_SUBPAGE_FAULTS, HOTPLUG_SMT, SMT_NUM_THREADS_DYNAMIC, ARCH_SUPPORTS_SCHED_SMT, ARCH_SUPPORTS_SCHED_CLUSTER, ARCH_SUPPORTS_SCHED_MC, SCHED_SMT, SCHED_CLUSTER, SCHED_MC, HOTPLUG_CORE_SYNC, HOTPLUG_CORE_SYNC_DEAD, HOTPLUG_CORE_SYNC_FULL, HOTPLUG_SPLIT_STARTUP
- sourced Kconfig fragments: arch/$(SRCARCH)/Kconfig, kernel/gcov/Kconfig, scripts/gcc-plugins/Kconfig

## Control Flow
Kconfig processes the file declaratively: sourced fragments are pulled in first, then symbol defaults, dependencies, and `select` relations shape which menu entries and generated configuration symbols become available.

## Dependencies
- sourced fragments: arch/$(SRCARCH)/Kconfig, kernel/gcov/Kconfig, scripts/gcc-plugins/Kconfig
- system/library features touched directly: ptrace, mmap, signal, sigaction, objcopy, nm

## Integration Points
- Its symbols are not useful alone; they influence generated `.config` state only when selected by the kernel Kconfig engine and other sourced fragments.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.
- Tracing logic depends on kernel ptrace semantics and child stop states; regressions often manifest as hangs or misleading unwind failures rather than clean assertions.
- Memory-mapping and coredump paths are environment-dependent; filesystem policy, coredump configuration, or address-space layout changes can skip or distort the intended scenario.
- These files change policy or build graph behavior globally, so a local-looking edit can ripple into many unrelated targets.

## Test/Build Signals
- The practical signal is whether the expected menu entries, defaults, and generated config symbols appear during `make *config` workflows.

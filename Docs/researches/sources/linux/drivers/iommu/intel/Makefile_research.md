# Research: sources/linux/drivers/iommu/intel/Makefile

## Purpose
This Makefile lists the object files that compose Intel IOMMU support and conditionally includes optional DMAR, debug, SVM, IRQ remapping, and performance-monitoring pieces.

## Important APIs/Data Structures
The core object list is `iommu.o pasid.o nested.o cache.o prq.o`. Conditional object mappings include `dmar.o trace.o`, `perf.o`, `debugfs.o`, `svm.o`, `irq_remapping.o`, and `perfmon.o`.

## Control Flow
Kbuild always adds core Intel IOMMU objects via `obj-y`. Additional objects are included based on config symbols such as `CONFIG_DMAR_TABLE`, `CONFIG_DMAR_PERF`, `CONFIG_INTEL_IOMMU_DEBUGFS`, `CONFIG_INTEL_IOMMU_SVM`, `CONFIG_IRQ_REMAP`, and `CONFIG_INTEL_IOMMU_PERF_EVENTS`.

## Dependencies
It depends on symbols declared in `intel/Kconfig` and broader IRQ/perf/debugfs configs. The unconditional `cache.o` links the cache tag and invalidation code in `cache.c` into the Intel IOMMU build.

## Integration Points
This is the build integration point connecting Kconfig selection to compiled Intel IOMMU components. It also ensures tracing is built when DMAR table support is enabled.

## Risks
Because core objects are unconditional within the directory build, missing dependencies in Kconfig can surface as compile or link failures. Optional objects must align with feature guards in their source files.

## Test/Build Signals
Successful Intel IOMMU builds include the core object set. Enabling optional config symbols should visibly add the corresponding objects and resolve their exported/internal symbols.

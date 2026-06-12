# Research: sources/linux/kernel/irq/Kconfig

## Purpose
Defines configuration switches for the generic IRQ subsystem. The file lets architectures and test builds select optional IRQ mechanisms such as sparse descriptors, irq domains, generic chips, IPI handling, debugfs introspection, migration, and KUnit tests.

## Important APIs/data structures
Kconfig symbols include `GENERIC_IRQ_PROBE`, `GENERIC_IRQ_SHOW`, `GENERIC_IRQ_EFFECTIVE_AFF_MASK`, `GENERIC_PENDING_IRQ`, `GENERIC_IRQ_MIGRATION`, `GENERIC_IRQ_CHIP`, `IRQ_DOMAIN`, `IRQ_SIM`, `IRQ_DOMAIN_HIERARCHY`, `GENERIC_IRQ_IPI`, `GENERIC_IRQ_IPI_MUX`, `GENERIC_MSI_IRQ`, `SPARSE_IRQ`, `GENERIC_IRQ_DEBUGFS`, `IRQ_KUNIT_TEST`, and `GENERIC_IRQ_MULTI_HANDLER`.

## Control flow
Most symbols are silent booleans selected by architecture or subsystem code. User-visible prompts exist for `SPARSE_IRQ`, `GENERIC_IRQ_DEBUGFS`, and `IRQ_KUNIT_TEST`. Several symbols select prerequisites, such as `GENERIC_IRQ_CHIP` selecting `IRQ_DOMAIN`, `IRQ_SIM` selecting `IRQ_WORK` and `IRQ_DOMAIN`, and IPI/MSI options selecting hierarchical domains.

## Dependencies
Depends on global Kconfig symbols such as `SMP`, `DEBUG_FS`, `KUNIT`, `KUNIT_ALL_TESTS`, `CAVIUM_OCTEON_SOC`, and architecture selections.

## Integration points
Drives `kernel/irq/Makefile` object inclusion and conditional code inside IRQ source files. It also exposes developer test and debug features that alter runtime interfaces.

## Risks
Incorrect architecture selection can compile code paths without required lower-level chip/domain support. Debugfs and KUnit options are intentionally developer-oriented and should not be assumed present in production kernels. `DEPRECATED_IRQ_CPU_ONOFFLINE` is explicitly limited to old Octeon users.

## Test/build signals
Build signals are selected objects in `kernel/irq/Makefile`, successful dependency resolution, availability of `/sys/kernel/debug/irq` when debugfs is enabled, and `irq_test_cases` when `IRQ_KUNIT_TEST=y`.

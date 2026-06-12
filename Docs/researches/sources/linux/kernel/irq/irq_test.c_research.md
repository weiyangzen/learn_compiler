# Research: sources/linux/kernel/irq/irq_test.c

## Purpose
Provides KUnit tests for selected generic IRQ management behaviors, especially disable-depth handling, freeing disabled IRQs, managed shutdown/startup, and CPU hotplug interaction.

## Important APIs/data structures
Defines `fake_irq_chip` with no-op operations and an affinity callback that updates effective affinity. Test helpers include `irq_test_setup_fake_irq()`. Test cases are `irq_disable_depth_test`, `irq_free_disabled_test`, `irq_shutdown_depth_test`, and `irq_cpuhotplug_test`, registered in `irq_test_suite`.

## Control flow
Each test allocates a sparse IRQ descriptor, installs the fake chip and `handle_simple_irq`, clears `NOREQUEST`, requests the IRQ with a noop handler, manipulates disable/free/shutdown/hotplug operations, and asserts descriptor depth plus `irq_data` activated/started/managed state. CPU hotplug tests skip when SMP, CPU1, hotpluggability, or online state is unavailable.

## Dependencies
Depends on KUnit, sparse IRQ descriptors, irqdomain descriptor allocation, CPU hotplug helpers, core IRQ request/free APIs, and internal IRQ helpers.

## Integration points
Built from `kernel/irq/Makefile` when `CONFIG_IRQ_KUNIT_TEST` is enabled. It directly exercises functions from `chip.c`, `irqdesc.c`, request management, and CPU hotplug IRQ migration.

## Risks
Tests alter CPU hotplug state by removing and adding CPU1, so they require a controlled KUnit environment. Some paths are skipped rather than failed when platform prerequisites are absent. The fake chip may not expose hardware-specific failures.

## Test/build signals
Build requires `KUNIT=y` and `SPARSE_IRQ`. Runtime signal is KUnit suite `irq_test_cases` passing or clearly skipping platform-dependent CPU hotplug scenarios.

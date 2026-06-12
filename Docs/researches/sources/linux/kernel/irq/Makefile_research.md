# Research: sources/linux/kernel/irq/Makefile

## Purpose
Specifies which generic IRQ subsystem objects are built unconditionally and which are controlled by Kconfig symbols.

## Important APIs/data structures
The unconditional `obj-y` core contains `irqdesc.o`, `handle.o`, `manage.o`, `spurious.o`, `resend.o`, `chip.o`, `dummychip.o`, `devres.o`, and `kexec.o`. Conditional objects include `generic-chip.o`, `autoprobe.o`, `irqdomain.o`, `irq_sim.o`, `proc.o`, `migration.o`, `cpuhotplug.o`, `pm.o`, `msi.o`, `ipi.o`, `ipi-mux.o`, `affinity.o`, `debugfs.o`, `matrix.o`, and `irq_test.o`.

## Control flow
Kbuild expands each `obj-$(CONFIG_...)` line based on the final kernel configuration. The resulting object list determines which APIs are linked into the kernel image or module build.

## Dependencies
Depends directly on the symbols defined in `kernel/irq/Kconfig` plus broader symbols such as `PROC_FS`, `PM_SLEEP`, and `SMP`.

## Integration points
Connects configuration decisions to the implementation files in this work item. For example, `CONFIG_GENERIC_IRQ_CHIP` gates `generic-chip.c`, `CONFIG_GENERIC_IRQ_MIGRATION` gates `cpuhotplug.c`, and `CONFIG_IRQ_KUNIT_TEST` gates `irq_test.c`.

## Risks
Missing object selection can produce unresolved references if Kconfig dependencies are wrong. Conversely, enabling optional objects without the required architecture support can expose APIs that cannot function at runtime.

## Test/build signals
The primary signal is a successful Kbuild link for selected configurations. Specific feature signals are presence of generated objects in build logs and availability of optional runtime interfaces such as proc, debugfs, IPI, MSI, and KUnit tests.

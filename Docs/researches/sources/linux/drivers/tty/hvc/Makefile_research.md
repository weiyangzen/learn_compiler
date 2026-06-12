# Research: sources/linux/drivers/tty/hvc/Makefile

## Purpose
This Makefile maps HVC Kconfig symbols to backend and common hypervisor virtual console object files. It is the Kbuild bridge between `drivers/tty/hvc/Kconfig` and the HVC implementation sources.

## Important APIs and Data Structures
This file does not define runtime APIs. Important build mappings include `CONFIG_HVC_DRIVER` to `hvc_console.o`, `CONFIG_HVC_IRQ` to `hvc_irq.o`, `CONFIG_HVC_CONSOLE` to `hvc_vio.o hvsi_lib.o`, `CONFIG_HVC_OPAL` to `hvc_opal.o hvsi_lib.o`, `CONFIG_HVC_OLD_HVSI` to `hvsi.o`, `CONFIG_HVC_RTAS` to `hvc_rtas.o`, `CONFIG_HVC_DCC` to `hvc_dcc.o`, `CONFIG_HVC_XEN` to `hvc_xen.o`, `CONFIG_HVC_IUCV` to `hvc_iucv.o`, `CONFIG_HVC_UDBG` to `hvc_udbg.o`, `CONFIG_HVC_RISCV_SBI` to `hvc_riscv_sbi.o`, and `CONFIG_HVCS` to `hvcs.o`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment and compiles the corresponding object when the symbol is enabled. Built-in backends link into the kernel; modular tristate backends such as `HVCS` can build as modules. Common objects are selected by the core symbols that individual backends select in Kconfig.

## Dependencies
Dependencies are inherited from `drivers/tty/hvc/Kconfig` and architecture/platform Kconfig. The Makefile assumes the HVC source files and shared `hvsi_lib.o` are present. `hvsi_lib.o` can be included by multiple enabled symbols, relying on Kbuild object handling for duplicate references in the same directory.

## Integration Points
This file is reached from `drivers/tty/Makefile` when `CONFIG_HVC_DRIVER` causes the parent to descend into `hvc/`. It provides the object-level integration for all HVC backends and common infrastructure. The selected objects then integrate with the TTY and console core through their C implementations.

## Risks
Incorrect symbol mappings would silently omit a backend or compile an object without its required platform support. Shared `hvsi_lib.o` selection from both pSeries HVC and OPAL must remain consistent with the source dependencies. Since most symbols are bool rather than tristate, expected module behavior must be checked against Kconfig before changing object assignments.

## Test/Build Signals
Build signals include seeing `hvc_console.o` when any backend selects `HVC_DRIVER`, `hvc_irq.o` when interrupt-based backends select `HVC_IRQ`, and the backend object matching each enabled Kconfig symbol. Full kernel builds for pSeries, PowerNV, Xen, s390, ARM DCC, and RISC-V SBI configurations validate that the Makefile and Kconfig remain aligned.

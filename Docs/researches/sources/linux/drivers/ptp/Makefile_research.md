# Research: sources/linux/drivers/ptp/Makefile

## Purpose
`drivers/ptp/Makefile` maps PTP Kconfig symbols to the core PTP object and individual PTP hardware/virtual clock driver objects.

## Important APIs/Data Structures
- `ptp-y` builds the core module/object from `ptp_clock.o`, `ptp_chardev.o`, `ptp_sysfs.o`, and `ptp_vclock.o`.
- `ptp_kvm-$(CONFIG_X86)` and `ptp_kvm-$(CONFIG_HAVE_ARM_SMCCC)` choose architecture-specific KVM PTP components.
- `obj-$(CONFIG_...)` entries map each driver symbol to its object, including `ptp_clockmatrix.o`, `ptp_fc3.o`, `ptp_idt82p33.o`, `ptp_dfl_tod.o`, and `ptp_dte.o` in this work item.

## Control Flow
During kernel build, Kbuild evaluates each `CONFIG_*` value. Built-in symbols add objects to vmlinux; modular symbols build corresponding `.ko` modules. The core `ptp.o` combines multiple framework objects while most hardware drivers are single-object modules.

## Dependencies
This file depends on Kconfig having selected valid symbols and on the source files listed by the object rules. It also depends on Kbuild composite-object semantics for `ptp-y` and `ptp_kvm-*`.

## Integration Points
It connects `Kconfig` choices to the C files in `drivers/ptp` and determines module names documented in Kconfig help text, such as `ptp`, `ptp_dte`, `ptp_clockmatrix`, `ptp_fc3`, and `ptp_idt82p33`.

## Risks
Adding a driver symbol without a matching object rule, or renaming files without updating this Makefile, causes silent non-builds or link failures. Composite objects must include all framework pieces needed by exported APIs and character-device operations.

## Test/Build Signals
Signals are visible in `make V=1 drivers/ptp/`, generated modules matching Kconfig help names, and no unresolved PTP framework symbols when drivers are built-in or modular.

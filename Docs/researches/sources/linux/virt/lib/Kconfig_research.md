# Research: sources/linux/virt/lib/Kconfig

## Purpose

`Kconfig` defines the virtualization-library configuration symbol used to build the IRQ bypass manager. It is intentionally minimal: `IRQ_BYPASS_MANAGER` is a tristate helper selected by virtualization drivers rather than a user-facing menu entry.

## Important APIs/Data Structures

- `config IRQ_BYPASS_MANAGER` declares the build-time symbol.
- `tristate` allows the manager to be built in, built as a module, or omitted depending on reverse dependencies.
- There are no runtime APIs in this file; the API surface is the Kconfig symbol consumed by `sources/linux/virt/lib/Makefile` and code guarded by IRQ-bypass support.

## Control Flow

Kconfig evaluation records whether `CONFIG_IRQ_BYPASS_MANAGER` is `y`, `m`, or unset. That value is later consumed by kbuild to decide whether `irqbypass.o` participates in the build. No prompts or dependencies are expressed locally, so selection and dependency policy must come from other Kconfig files.

## Dependencies

- Depends on the kernel Kconfig language and kbuild's `CONFIG_*` expansion.
- Paired with `sources/linux/virt/lib/Makefile`, which uses `obj-$(CONFIG_IRQ_BYPASS_MANAGER)`.
- Runtime dependents include IRQ producer/consumer users such as KVM irqfd and VFIO/MSI-related code when IRQ bypass is enabled.

## Integration Points

- Enables `sources/linux/virt/lib/irqbypass.c`.
- Provides the common switch for modules that register `struct irq_bypass_producer` and `struct irq_bypass_consumer`.
- It is typically selected by virtualization subsystems needing direct interrupt forwarding or posted-interrupt style acceleration.

## Risks

- With no local prompt or dependencies, incorrect reverse dependency setup elsewhere can silently omit the manager or build it without needed users.
- Tristate mismatches can matter if producers or consumers are built-in while the manager is modular and symbol availability is not arranged correctly.
- Because this file carries no help text, maintainers must inspect consumers to understand when the symbol should be selected.

## Test/Build Signals

- Build signal: `CONFIG_IRQ_BYPASS_MANAGER=y` or `m` should cause `irqbypass.o` to be included by the adjacent Makefile.
- Build signal: unset `CONFIG_IRQ_BYPASS_MANAGER` should omit the object and leave IRQ-bypass users on their non-bypass paths.
- Kconfig validation is mostly through allmodconfig/allyesconfig and configurations where KVM/VFIO IRQ bypass users are toggled.

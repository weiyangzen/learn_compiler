# Research: sources/linux/virt/lib/Makefile

## Purpose

`Makefile` wires the virtualization-library object build. Its only functional rule builds the IRQ bypass manager object when `CONFIG_IRQ_BYPASS_MANAGER` is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_IRQ_BYPASS_MANAGER) += irqbypass.o` is the sole kbuild rule.
- The build artifact is `irqbypass.o`, implemented by `sources/linux/virt/lib/irqbypass.c`.
- There are no C APIs in this file; it exports the object into the kernel/module link graph.

## Control Flow

During kbuild evaluation, the `obj-*` assignment expands according to `CONFIG_IRQ_BYPASS_MANAGER`. If the symbol is `y`, `irqbypass.o` is linked into the built-in object list for this directory. If it is `m`, it is built as module content. If unset, the source is skipped.

## Dependencies

- Depends on the adjacent `Kconfig` symbol.
- Depends on kbuild's standard `obj-y`/`obj-m` handling.
- Runtime symbol users are in KVM/VFIO IRQ bypass paths, but the Makefile itself only references `irqbypass.o`.

## Integration Points

- Connects `sources/linux/virt/lib/irqbypass.c` to kernel builds.
- Provides the common object that exports `irq_bypass_register_producer()`, `irq_bypass_unregister_producer()`, `irq_bypass_register_consumer()`, and `irq_bypass_unregister_consumer()`.
- Allows architecture and virtualization drivers to depend on one shared manager rather than duplicate matching logic.

## Risks

- Any rename of `irqbypass.c` or the Kconfig symbol must be synchronized here.
- Tristate linkage must match external users; unresolved references can occur if callers are not guarded by the same or compatible config logic.
- Since this directory currently has only one object, accidental rule deletion would remove the entire virtualization library output.

## Test/Build Signals

- `make` with `CONFIG_IRQ_BYPASS_MANAGER=y` should compile `virt/lib/irqbypass.o`.
- `CONFIG_IRQ_BYPASS_MANAGER=m` should produce module output containing the same object.
- `CONFIG_IRQ_BYPASS_MANAGER` unset should skip compilation of `irqbypass.c`.

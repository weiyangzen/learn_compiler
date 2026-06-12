# Research: sources/linux/arch/s390/pci/pci_kvm_hook.c

## Purpose
Defines the global zPCI-to-KVM hook object used to let KVM or VFIO-specific code register
architecture callbacks without creating a hard link dependency here.

## Important APIs/Data Structures
The entire file is centered on the exported global `struct zpci_kvm_hook zpci_kvm_hook`. There are
no local helper functions or private state machines.

## Control Flow
Control flow is passive: the object is zero-initialized at load time and later filled or consumed by
other compilation units. This file exists purely to provide one canonical definition site for the
symbol.

## Dependencies
Depends on the `linux/kvm_host.h` declaration of `struct zpci_kvm_hook` and on `linux/export.h` for
symbol export. It deliberately avoids deeper zPCI logic.

## Integration Points
Integration is broad but indirect: any KVM, VFIO, or virtualization support code that wants to
exchange zPCI callbacks uses this single exported object. That keeps the ownership model simple and
avoids duplicate symbol definitions.

## Risks
The main risk is that the hook object has no local validation or locking policy here, so correctness
depends entirely on external users coordinating updates and reads. Because the file is intentionally
thin, misuse is harder to diagnose from this compilation unit alone.

## Test/Build Signals
Build signals are the single `EXPORT_SYMBOL_GPL(zpci_kvm_hook)` declaration. There are no tests or
runtime behavior in the file itself.

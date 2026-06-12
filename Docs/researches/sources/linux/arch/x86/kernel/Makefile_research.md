# Research: sources/linux/arch/x86/kernel/Makefile

## Purpose
Defines the x86 kernel core object graph for `arch/x86/kernel`, including unconditional objects and configuration-gated subsystems such as ACPI, KVM guest support, FPU, tracing, kprobes, reboot, and compatibility code.

## Important APIs/Data Structures
This is a build manifest rather than a C API. Significant interfaces are the `obj-y` and `obj-$(CONFIG_...)` assignments that determine which compilation units become part of the final x86 kernel image.

## Control Flow
Kbuild evaluates configuration symbols and appends the matching objects or subdirectories. The resulting control flow is build-time composition: boot code, interrupt code, ACPI, CPU support, tracing, virtualization, and compat pieces are included only when their configuration predicates are true.

## Dependencies
Depends on the global kernel Kbuild system and on every source file/subdirectory named in the assignments. Within this bounded subset, it directly integrates the `acpi/` subtree and other x86 core objects.

## Integration Points
Acts as the top-level integration point for x86 kernel functionality. It wires architecture code into the overall kernel build and controls feature presence based on configuration.

## Risks
Configuration mistakes here can silently omit required objects or include incompatible ones, yielding link failures, missing runtime features, or boot regressions. Because many arch features are conditional, dependency drift is a real maintenance risk.

## Test/Build Signals
Primary signals are successful Kbuild evaluation, object compilation, and final link for target x86 configurations. Feature-specific runtime signals depend on whether the expected objects were actually built into the kernel.

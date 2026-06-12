# Research: sources/linux/arch/arm/probes/kprobes/Makefile

## Purpose
This make fragment selects the ARM kprobes implementation objects for the current kernel configuration. It gates ARM-vs-Thumb action/checker sources, optprobe support, and the architecture test module composition.

## Important APIs/Data Structures
- `obj-$(CONFIG_KPROBES)` pulls in the core implementation and shared action/checker objects.
- `obj-$(CONFIG_ARM_KPROBES_TEST)` builds the `test-kprobes` object aggregate.
- `test-kprobes-objs` starts with `test-core.o` and appends ISA-specific test sources.
- `ifdef CONFIG_THUMB2_KERNEL` switches between Thumb implementations (`actions-thumb.o`, `checkers-thumb.o`, `test-thumb.o`) and classic ARM implementations (`actions-arm.o`, `checkers-arm.o`, `opt-arm.o`, `test-arm.o`).
- `KASAN_SANITIZE_actions-*.o := n` disables KASAN instrumentation for low-level action helpers that execute unusual instruction sequences.

## Control Flow
At build time, Kconfig symbols determine which object files are linked. Shared core logic and common action/checker helpers are always present when `CONFIG_KPROBES` is enabled. The ISA-specific branch is exclusive: Thumb2 kernels get Thumb action/checker/test objects, while non-Thumb2 kernels get ARM action/checker/test objects plus ARM optprobe support.

## Dependencies
- Kernel Kbuild machinery.
- Configuration symbols `CONFIG_KPROBES`, `CONFIG_ARM_KPROBES_TEST`, `CONFIG_THUMB2_KERNEL`, and `CONFIG_OPTPROBES`.

## Integration Points
- The file binds together all listed implementation sources in this subset.
- Test object composition here determines which reports in this work item are linked into the kprobe test binary.
- The absence of `opt-arm.o` on Thumb2 builds is a design signal: the optimization path documented in `opt-arm.c` is ARM-only.

## Risks
- Build composition is configuration-sensitive. A report reader should not assume ARM and Thumb action files coexist in one binary.
- Disabling KASAN on action objects reduces sanitizer coverage in the most delicate execution paths.
- Test coverage varies by configuration because only one ISA-specific test source is linked at once.

## Test/Build Signals
- `CONFIG_ARM_KPROBES_TEST` is the switch that turns the large `test-core.c` harness and ISA-specific test case generators into a built artifact.
- `CONFIG_OPTPROBES` being limited to non-Thumb builds matches the ARM-only optimized probe implementation in this subset.

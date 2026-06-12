# Research: sources/linux/arch/loongarch/kernel/Makefile

## Purpose
Builds the core LoongArch kernel object set, selecting always-linked entry, MM, trap, and process files plus optional objects behind CONFIG feature gates.

## Important APIs/Data Structures
The file is mostly declarative; its main API is the set of constants, build variables, or layout definitions in the file body.

## Control Flow
Control flow is build-time only: the file contributes unconditional `obj-y` members for core boot/entry/process code, then adds optional objects behind `CONFIG_*` guards such as ACPI, EFI, FTRACE, SMP, KEXEC, KGDB, and unwinder variants. It also strips ftrace instrumentation from sensitive objects and disables KASAN for selected early/low-level files.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax. Important configuration gates are `CONFIG_ACPI`, `CONFIG_EFI`, `CONFIG_CPU_HAS_FPU`, `CONFIG_CPU_HAS_LBT`, `CONFIG_ARCH_STRICT_ALIGN`, `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_MODULES`, `CONFIG_STACKTRACE`, `CONFIG_PROC_FS`.

## Integration Points
Its integration point is kbuild itself: every object listed here becomes part of the LoongArch kernel image or a feature-dependent optional object.

## Risks
Build metadata errors are high leverage: a single wrong object/header selection can silently drop architecture functionality or ship the wrong ABI surface. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_ACPI`, `CONFIG_EFI`, `CONFIG_CPU_HAS_FPU`, `CONFIG_CPU_HAS_LBT`, `CONFIG_ARCH_STRICT_ALIGN`, `CONFIG_FUNCTION_TRACER`.

## Test/Build Signals
Build signal comes directly from whether the listed objects compile and link into the LoongArch kernel image under the relevant CONFIG matrix.

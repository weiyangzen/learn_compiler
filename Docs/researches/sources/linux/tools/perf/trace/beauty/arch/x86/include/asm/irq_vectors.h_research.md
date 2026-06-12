# Research: sources/linux/tools/perf/trace/beauty/arch/x86/include/asm/irq_vectors.h

## Purpose
This header is a local x86 IRQ vector definition source used by perf trace beauty code. It mirrors the kernel's interrupt-vector layout so perf can translate x86 vector numbers into meaningful names.

## Important APIs/data structures
The file provides preprocessor constants rather than functions. Important definitions include `NMI_VECTOR`, `FIRST_EXTERNAL_VECTOR`, `IA32_SYSCALL_VECTOR`, `ISA_IRQ_VECTOR(irq)`, special APIC/IPI vectors from `POSTED_INTR_NESTED_VECTOR` through `SPURIOUS_APIC_VECTOR`, `NR_VECTORS`, `FIRST_SYSTEM_VECTOR`, `NR_EXTERNAL_VECTORS`, `NR_SYSTEM_VECTORS`, and `NR_IRQS`.

## Control flow
There is no runtime control flow. Preprocessor conditionals compute vector boundaries and IRQ limits based on configuration macros such as `CONFIG_X86_LOCAL_APIC`, `CONFIG_HYPERV`, `CONFIG_X86_IO_APIC`, and `CONFIG_PCI_MSI`.

## Dependencies
The header includes `<linux/threads.h>` and depends on kernel-style configuration macros and constants like `NR_CPUS` and `MAX_IO_APICS`.

## Integration points
Perf trace beauty generators and formatters can include this header to build x86 IRQ vector string tables. The generated names feed functions declared in `beauty.h`, such as x86 IRQ vector scnprintf/string-to-value helpers.

## Risks
The file must stay synchronized with kernel x86 vector assignments. Conditional definitions mean generated output can differ depending on the build configuration seen by the tools build. Incorrect vector values would cause misleading perf trace output.

## Test/build signals
Build success confirms the mirrored header is self-contained enough for tools/perf. Functional validation comes from perf trace output or generated tables correctly recognizing x86 vector names and numeric fallbacks.

# Research: sources/linux/arch/parisc/kernel/processor.c

## Purpose
Owns CPU discovery and per-CPU initialization for PARISC, from PDC model probing through `/proc/cpuinfo` rendering.

## Important APIs/Data Structures
- Functions: `init_percpu_prof()`, `processor_probe()`, `collect_boot_cpu_data()`, `init_per_cpu()`, `show_cpuinfo()`, `processor_init()`.
- Key data structures: `struct system_cpuinfo_parisc`, `struct cpuinfo_parisc`, `struct pdc_pat_cpu_num`, `struct irqaction`, `struct pdc_coproc_cfg`.
- Notable macros/constants: `p`.

## Control Flow
Boot code first fills `boot_cpu_data`, then CPU discovery claims PARISC processor devices, populates `per_cpu(cpu_data, ...)`, registers topology, and enables per-CPU hardware state such as the FP coprocessor. User-visible CPU reporting iterates online CPUs and prints boot-model plus topology and capability data.

## Dependencies
- Direct header dependencies include `<linux/delay.h>`, `<linux/init.h>`, `<linux/mm.h>`, `<linux/module.h>`, `<linux/seq_file.h>`, `<linux/random.h>`, `<linux/slab.h>`, `<linux/cpu.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Exports symbols to the wider kernel: `boot_cpu_data`, `_parisc_requires_coherency`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `p`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.

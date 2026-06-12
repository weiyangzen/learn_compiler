# Research: sources/linux/drivers/irqchip/irq-loongson-eiointc.c

## Purpose
This file implements the Loongson Extended I/O Interrupt Controller. It manages up to 256 external vectors, node and CPU routing, SMP affinity, parent CPU interrupt pin cascades, ACPI/OF initialization, and resume reprogramming.

## Important APIs/Data Structures
`struct eiointc_priv` stores node identity, vector count, node/cpu masks, fwnode, irqdomain, flags, parent hwirq, and per-vector-register route metadata. `struct eiointc_ip_route` describes which ISR register range a parent interrupt pin handles. `eiointc_irq_chip` provides edge IRQ mapping with optional SMP affinity.

## Control Flow
Initialization builds CPU/node span masks from firmware node maps, creates a linear irqdomain, enables virtual EXTIOI CPU encoding when available, records the instance, optionally enables multi-parent-IP routing under hypervisor mode, installs chained handlers, programs router state for CPU0, registers syscore resume and CPU hotplug callbacks for the first instance, and parses cascaded ACPI PCH PIC/MSI domains. Dispatch reads and clears ISR bitmaps for the assigned register range and handles each set vector through the EIOINTC domain. Affinity masks a vector, changes route registers, then unmasks it.

## Dependencies
The driver depends on LoongArch IOCSR/CSR helpers, NUMA CPU-node mapping, KVM paravirtual feature detection, cpuhotplug, syscore ops, chained IRQ helpers, ACPI MADT parsing, and Loongson shared PCH/MSI structures from `irq-loongson.h`.

## Integration Points
ACPI entry `eiointc_acpi_init()` is invoked by the CPU interrupt controller and registers EIOINTC domains as parents for PCH PIC and MSI groups. OF entries bind `loongson,ls2k0500-eiointc` and `loongson,ls2k2000-eiointc`. The controller cascades from CPU interrupt pins and may provide the parent for PCH/MSI interrupt domains unless AVEC handles MSI.

## Risks
Routing differs between physical, virtual CPU-encoded, and multi-IP hypervisor modes; wrong flags can send vectors to the wrong CPU pin. `nr_pics` and `eiointc_priv[]` are global, so multi-controller setup depends on stable probe ordering. Resume only reinitializes routing from CPU0. Affinity relies on intersection of requested CPUs, online CPUs, and controller CPU span.

## Test/Build Signals
Build requires LoongArch, ACPI or OF, cpuhotplug, syscore, and Loongson support headers. Runtime signals include successful domain creation, correct route programming, vector dispatch without spurious reports, working affinity migration, correct PCH PIC/MSI cascade setup, and restored interrupt delivery after resume.

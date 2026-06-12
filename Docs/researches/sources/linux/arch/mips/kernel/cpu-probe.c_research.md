# Research: sources/linux/arch/mips/kernel/cpu-probe.c

## Purpose
Performs full-featured MIPS CPU capability detection for non-R3K systems, decoding CP0 config registers, vendor PRID values, guest/virtualization support, FTLB/MMID quirks, ELF platform strings, and hardware capability bits.

## Important APIs/Data Structures
Important APIs are `cpu_probe`, `cpu_report`, `check_bugs32`, `cpu_disable_mmid`, `cpu_set_cluster`, `cpu_set_core`, `cpu_set_vpe_id`, and the many internal decode/probe helpers such as `decode_configs`, `cpu_probe_mips`, `cpu_probe_broadcom`, `cpu_probe_ingenic`, and `cpu_probe_vz`.

## Control Flow
Boot-time probing initializes `cpuinfo_mips`, reads PRID/config registers, dispatches to vendor-specific probe paths, decodes ISA/cache/TLB/ASE features, applies command-line disables and errata workarounds, sets ELF platform/HWCAP state, probes guest/virtualization capabilities, derives virtual-address width, and reserves exception-vector space. Later helpers report the result or disable MMID if hardware support proves unreliable.

## Dependencies
Depends on a large swath of MIPS architecture support: CP0 accessors, FPU/MSA/watch/spram helpers, MMU context code, virtualization registers, Loongson CPUCFG emulation, and many feature macros.

## Integration Points
This file is foundational for the entire architecture. Its outputs drive exception handling, TLB management, userspace ABI exposure (`elf_hwcap`, `__elf_platform`), cache/MMU policy, SMP topology, and virtualization behavior.

## Risks
CPU probing is easy to get subtly wrong because it encodes vendor-specific behavior and architectural quirks. A mistaken feature bit here propagates into many unrelated subsystems and can misconfigure the kernel long before a clear fault appears.

## Test/Build Signals
Build signal is successful compilation across many config combinations. Runtime evidence includes boot CPU report lines, sane `/proc/cpuinfo`-style characteristics, stable MMU behavior, and correct userspace HWCAP/ELF platform exposure.

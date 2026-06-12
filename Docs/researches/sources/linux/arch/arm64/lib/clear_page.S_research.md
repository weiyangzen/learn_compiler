# Research: sources/linux/arch/arm64/lib/clear_page.S

## Purpose
This file provides the architecture-optimized page clearing primitive for ARM64. It zeroes one page using MOPS when available, otherwise DC ZVA, and finally a store-pair fallback.

## Important APIs/Data Structures
The exported API is `clear_page`, implemented by `__pi_clear_page`. It relies on `PAGE_SIZE`, assembler alternative patching, and the `dczid_el0` register to discover DC ZVA behavior.

## Control Flow
Execution first checks the `ARM64_HAS_MOPS` alternative path and uses `setpn/setmn/seten` if supported. Without MOPS, it probes `dczid_el0`; if DC ZVA is allowed, it loops over cache-line-sized zeroing operations until the page boundary. If ZVA is prohibited, it falls back to repeated `stnp xzr, xzr` stores over the page.

## Dependencies
The file depends on `<asm/assembler.h>`, `<asm/page.h>`, and the alternatives framework included through the assembler support headers. It is built through [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
Higher-level MM code such as page allocation and clear-on-alloc paths consume `clear_page`. Its performance also complements MTE-specific zero-and-tag helpers in [`sources/linux/arch/arm64/lib/mte.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/mte.S).

## Risks
The main risks are incorrect handling of ZVA prohibition, wrong page-boundary termination, or mismatched alternative patching for MOPS-capable CPUs. Because it writes raw memory without extra checks, any off-by-one bug corrupts adjacent pages.

## Test/Build Signals
Build signals are successful assembly and exported symbol generation. Runtime signals are correct page zeroing, no alignment faults, and expected performance differences across MOPS, ZVA, and pure-store fallback hardware.

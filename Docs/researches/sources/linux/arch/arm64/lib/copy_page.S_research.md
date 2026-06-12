# Research: sources/linux/arch/arm64/lib/copy_page.S

## Purpose
This file provides the page-to-page copy primitive for ARM64, optimized for aligned whole-page transfers.

## Important APIs/Data Structures
The exported API is `copy_page`, implemented by `__pi_copy_page`. It uses `PAGE_SIZE`, optional MOPS copy instructions, and a hand-unrolled register pipeline with `ldp/stnp` pairs.

## Control Flow
The function first checks for a MOPS-capable fast path using `cpypwn/cpymwn/cpyewn`. Otherwise it loads eight register pairs from the source, advances source and destination in 128-byte chunks, and streams stores/loads until the page boundary, followed by a final store drain.

## Dependencies
It depends on assembler support, page constants, CPU feature detection, and alternatives patching. It is built via [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
Higher-level copy helpers such as [`sources/linux/arch/arm64/mm/copypage.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/copypage.c) call `copy_page` before cache and MTE tag handling. It is also a general architecture primitive that other whole-page moves can reuse.

## Risks
Because the loop is fully unrolled and address arithmetic is manual, boundary mistakes or register-pipeline mismatches would corrupt entire pages. Feature-patching mistakes around MOPS would also be hard to diagnose because both paths are valid but differ significantly.

## Test/Build Signals
Build success and exported symbol presence are the first checks. Runtime validation is page-for-page equality after copies, no faults on aligned inputs, and expected performance on MOPS versus non-MOPS hardware.

# Research: sources/linux/arch/arm64/kernel/hibernate-asm.S

## Purpose
Contains the assembly resume stub that runs from a safe executable page while the hibernation image overwrites the live kernel text and page tables.

## Important APIs/Data Structures
The exported entry is `swsusp_arch_suspend_exit`. It consumes arguments for temporary/restored page tables, `cpu_resume`, the restore page list, optional EL2 vectors, and a zero page used for break-before-make TTBR switching.

## Control Flow
The stub first switches TTBR1 to a copied linear map, walks `restore_pblist`, copies each saved page back to its original address with `copy_page`, and cleans the restored page to PoU. After the list is exhausted it switches to the restored kernel TTBR1, invalidates I-cache/TLB state, optionally issues `hvc #0` to reinitialize EL2 vectors, and returns to the C resume helper.

## Dependencies
Uses hibernation offset constants from `asm-offsets.h`, break-before-make and cache macros from arm64 assembler headers, and assumes `copy_page` plus cache-maintenance alternatives are available in a position-independent form.

## Integration Points
Called from `swsusp_arch_resume()` after C code allocates the safe page, copies this text into it, and prepares temporary translation tables. It bridges the high-level hibernation logic with the low-level memory-image restore sequence.

## Risks
The code executes while page tables and text are being overwritten, so it cannot rely on ordinary symbol calls or stale mappings. Cache-maintenance mistakes can leave restored executable text incoherent across CPUs. The EL2 reentry path is optional and easy to misuse if the resumed kernel address layout differs.

## Test/Build Signals
This file is only relevant when hibernation is enabled. Its build signal is the dedicated `.hibernate_exit.text` section and the fact that the C hibernation code measures and copies this region explicitly.

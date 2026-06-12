# Research: sources/linux/arch/sparc/kernel/head_32.S

## Purpose
Contains the SPARC32 kernel’s earliest boot path. It validates PROM/MMU assumptions, copies selected PROM trap handlers, remaps the kernel to `KERNBASE` when necessary, and transitions from loader/PROM state into the kernel’s own virtual layout and trap table.

## Important APIs/Data Structures
- Includes the SPARC32 trap table via `ttable_32.S`.
- Exports boot header fields such as `root_flags`, `root_dev`, `sparc_ramdisk_image`, and `sparc_ramdisk_size`.
- Uses PROM vectors and MMU control registers, plus symbols like `gokernel`, `go_to_highmem`, and `t_irq14`.

## Control Flow
- Entry `gokernel` captures PROM pointers, determines whether the image is already mapped at the linked virtual address, and preserves `%o7`.
- Copies the PROM level-14 clock handler into the kernel trap table slot so early timer behavior survives transition.
- If not already mapped, validates the platform and MMU type, then patches the level-1 page table so the low mapping also appears at `KERNBASE`.
- Separate paths handle LEON, Viking, and generic SRMMU details before branching to the high-memory continuation.

## Dependencies
- Depends on PROM calling conventions, SRMMU/LEON MMU register semantics, and the trap table include.
- Coupled to boot loaders through the `HdrS` header layout.

## Integration Points
- Front door from boot loader/PROM into the SPARC32 kernel.
- Hands off to later C boot code after establishing a stable mapped execution environment.

## Risks
- This file mutates MMU/page-table state before most kernel services exist; mistakes lead to immediate boot failure.
- Boot-header layout must remain compatible with external loaders such as SILO.

## Test/Build Signals
- Build signal is successful assembly and correct `HdrS` emission.
- Runtime signals are successful early remap, preserved timer trap handling, and progression into later kernel boot without PROM fallback failures.

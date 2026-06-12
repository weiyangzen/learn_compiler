# Research: sources/linux/arch/hexagon/kernel/vm_init_segtable.S

## Purpose
This assembly file defines and initializes the canonical Hexagon page-directory and I/O mapping tables used during early boot. It is the static MMU template consumed by `head.S` when establishing the kernel’s first usable mappings.

## Important APIs/Data Structures
Important symbols include `swapper_pg_dir`, `UART_PTE_ENTRY`, `_K_init_segtable`, and `_K_io_map`. The file defines macros such as `BKP`, `BKPG_IO`, `FOURK_IO`, and `L2_PTR` to encode page-table entries with the required VM attributes.

## Control Flow
The assembly emits the initial segment table data and provides helper entry points that populate or update the mapping structures for RAM and I/O windows. `head.S` later computes the physical address of `swapper_pg_dir` and hands it to the virtual machine monitor as the initial translation root.

## Dependencies
It depends on `asm/vm_mmu.h` for VM page-table bit encodings and on linker/layout assumptions about where these tables live in the image. Its entry points are architecture-specific and expect the VM environment defined in `asm/hexagon_vm.h`.

## Integration Points
This file is tightly coupled to `head.S`, which uses the exported `swapper_pg_dir` symbol during the first mapping transition. Later MM code such as `mm/init.c` and TLB helpers depend on the same translation model, even if they do not call these assembly helpers directly.

## Risks
Bad entry encoding or wrong mapping coverage can prevent the kernel from fetching instructions or accessing data immediately after the MMU transition. Early-I/O mapping mistakes are similarly dangerous because they can break the earliest console or timer accesses.

## Test/Build Signals
The file is always assembled as part of the VM object set. Runtime signals are mostly binary: the kernel either survives the initial mapping handoff and can access essential regions, or it fails extremely early.

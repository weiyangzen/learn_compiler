# Research: sources/linux/arch/powerpc/mm/nohash/Makefile

## Purpose
Defines the build composition for nohash/BookE PowerPC MM support and disables KCOV on especially early or sensitive files.

## Important APIs and Data Structures
- Important build objects are `mmu_context.o`, `tlb.o`, `tlb_low.o`, `kup.o`, `tlb_64e.o`, `tlb_low_64e.o`, `book3e_pgtable.o`, `44x.o`, `8xx.o`, `e500.o`, `kaslr_booke.o`, and `e500_hugetlbpage.o`.
- Build constraints `KCOV_INSTRUMENT_tlb.o := n` and `KCOV_INSTRUMENT_e500.o := n` are meaningful because they protect early boot/MMU code from unsafe coverage instrumentation.

## Control Flow
Kbuild selects common nohash MMU code unconditionally for this subdirectory, then adds subarchitecture-specific objects under `CONFIG_PPC_BOOK3E_64`, `CONFIG_44x`, `CONFIG_PPC_8xx`, `CONFIG_PPC_E500`, `CONFIG_RANDOMIZE_BASE`, and `CONFIG_HUGETLB_PAGE`.

## Dependencies
Depends on architecture Kconfig symbols and the broader PowerPC build system. The object matrix mirrors the runtime split between 44x, 8xx, e500, and Book3E64 implementations.

## Integration Points
This file is the build-time switchboard that decides which nohash MMU implementation backs the declarations in `mmu_decl.h`. It also ensures KASLR and hugetlb support are only compiled when the relevant platform supports them.

## Risks
Incorrect object selection would miswire the architecture backend long before runtime debugging is possible. Re-enabling KCOV on the sensitive files called out here could break early boot on Book3E systems.

## Test and Build Signals
The primary signals are successful compilation under the relevant config combinations and the explicit KCOV suppression for `tlb.o` and `e500.o`.

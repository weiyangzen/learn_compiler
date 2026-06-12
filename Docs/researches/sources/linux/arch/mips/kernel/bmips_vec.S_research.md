# Research: sources/linux/arch/mips/kernel/bmips_vec.S

## Purpose
Implements BMIPS reset, NMI, warm-restart, and secondary-startup vectors in assembly, including special handling for alternate CPU1 startup schemes and optional XKS01 enablement.

## Important APIs/Data Structures
Important symbols are `bmips_smp_movevec`, `bmips_reset_nmi_vec`, `bmips_secondary_reentry`, `bmips_smp_int_vec`, and `bmips_enable_xks01`, along with the exported vector-end labels used when copying vector code.

## Control Flow
The file optionally relocates an inconvenient CPU1 startup vector, handles reset/NMI entry, distinguishes real NMIs from SMP boot or warm-reset cases, performs minimal local cache/exception-base setup for secondaries, enables extended address-space features when supported, then transfers control to `start_secondary` or the generic NMI handler.

## Dependencies
Depends on BMIPS register definitions, assembly stackframe helpers, platform TLB setup (`plat_wired_tlb_setup`), `bmips_5xxx_init`, and generic secondary CPU entry points such as `start_secondary`.

## Integration Points
This file is wired directly into BMIPS exception-vector placement and SMP boot logic. It bridges hardware reset conditions to the common kernel CPU-start path.

## Risks
Vector code must be exact in size, placement, and calling convention. A small mistake can break NMI recovery, SMP boot, or standby resume before debugging output is available.

## Test/Build Signals
Build signal is successful assembly and symbol export. Runtime confidence comes from BMIPS secondary CPU startup, warm restart, and NMI handling on supported Broadcom cores.

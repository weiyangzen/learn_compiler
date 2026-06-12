# Research: sources/linux/arch/arm/mach-rpc/ecard-loader.S

## Purpose
Provides assembly trampolines for invoking vendor-supplied expansion-card loader code in the calling convention expected by the RiscPC ecard subsystem.

## Important APIs/Data Structures
- `ecard_loader_read` calls a loader routine to fetch one byte at a given card offset.
- `ecard_loader_reset` calls the card loader reset entry.
- The `CPSR2SPSR` macro snapshots CPSR into SPSR before branching into loader code.

## Control Flow
Each entry saves call-clobbered registers, reshuffles arguments into the form expected by the card loader, preserves processor status into SPSR, branches to the loader code, and restores registers on return.

## Dependencies
Depends on ARM assembler helpers and on `ecard.c` supplying the correct base/loader pointers and managing the special MMU environment needed to run vendor code.

## Integration Points
Called only from `ecard.c` when direct MMIO reads are not sufficient or when a card-provided loader is present.

## Risks
This code jumps into third-party card ROM routines. Any calling-convention mismatch or MMU/context mistake can crash the kernel or return bogus card metadata.

## Test/Build Signals
Validated indirectly through successful expansion-card probing and chunk-directory reads on hardware that requires loader assistance.

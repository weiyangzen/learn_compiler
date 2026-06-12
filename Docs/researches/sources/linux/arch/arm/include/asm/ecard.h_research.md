# Research: sources/linux/arch/arm/include/asm/ecard.h

## Purpose
Definitions for expansion cards 12-09-1997	RMK	Added interrupt enable/disable for card level

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `ecard_setirq`, `ecard_readchunk`, `ecard_request_resources`, `ecard_release_resources`, `ecardm_iomap`, `ecard_register_driver`, `ecard_remove_driver`.
- Important data structures include structs `ecard_id`, `in_ecid`, `expansion_card`, `in_chunk_dir`, `ecard_driver`.
- Notable macros or constants include `__ASM_ECARD_H`, `MANU_ACORN`, `PROD_ACORN_SCSI`, `PROD_ACORN_ETHER1`, `PROD_ACORN_MFM`, `MANU_ANT2`, `PROD_ANT_ETHER3`, `MANU_ATOMWIDE`, and 51 more.
- Extern symbols referenced or declared here include `ecard_bus_type`, `ecard_readchunk`, `ecard_request_resources`, `ecard_release_resources`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `ecard_setirq`, `ecard_readchunk`, `ecard_request_resources`, `ecard_release_resources`, and 3 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `ecard_id`, `in_ecid`, `expansion_card`, `in_chunk_dir`, `ecard_driver`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `ecard_bus_type`, `ecard_readchunk`, `ecard_request_resources`, `ecard_release_resources`, `ecard_setirq`, `ecardm_iomap`, `ecard_register_driver`, `ecard_remove_driver`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `__ASM_ECARD_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.

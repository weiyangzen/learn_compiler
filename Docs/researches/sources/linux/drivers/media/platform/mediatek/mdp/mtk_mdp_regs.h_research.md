# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.h

## Purpose
Declares helper functions that populate the legacy MDP VPU process parameters from driver context state.

## Important APIs/Data Structures
Function prototypes cover input/output addresses, source/destination sizes, source/destination formats, rotation/flip, and global alpha.

## Control Flow
No executable flow exists. The intended order is address setup, input/output geometry and format setup, control setup, then VPU process send.

## Dependencies
Relies on `struct mtk_mdp_ctx` and `struct mtk_mdp_addr` from the core header.

## Integration Points
Included by `mtk_mdp_m2m.c` and implemented by `mtk_mdp_regs.c`.

## Risks
The header does not encode ordering requirements; callers can send partially populated VSI data if they skip helpers.

## Test/Build Signals
Compile m2m and regs together. Runtime process failures can indicate incomplete or inconsistent parameter population.

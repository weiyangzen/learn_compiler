# Research: sources/linux/fs/xfs/scrub/rtsummary.h

## Purpose
This header defines shared state and helper declarations for realtime summary scrub and repair.

## Important APIs/Data Structures
`struct xchk_rtsummary` contains optional temp-exchange state, realtime allocation args, computed geometry (`rextents`, `rbmblocks`, `rsumblocks`, `rsumlevels`), reservation count, xfile copyout offset, and a flexible `words[]` buffer for block-sized summary comparison. It declares `xfsum_copyout` and `xrep_setup_rtsummary`.

## Control Flow
The header has no runtime control flow beyond configuration stubbing. With online repair, `xrep_setup_rtsummary` is declared; without it, the macro returns zero so scrub setup can continue without repair setup.

## Dependencies
The header depends on realtime summary raw word formats, realtime allocation args, scrub context declarations, and temp-exchange repair support when online repair is enabled.

## Integration Points
`rtsummary.c` allocates and uses this structure to compute and compare summary data. Repair code uses the same structure and `xfsum_copyout` to copy the computed summary image into replacement buffers.

## Risks
The flexible array must be allocated for at least one filesystem block of summary words because compare and repair paths copy block-sized chunks. Geometry fields must be filled only after rtgroup locks prevent growfsrt races.

## Test/Build Signals
Compile coverage should include online repair on/off. Runtime verification comes from rtsummary scrub comparing `words[]` contents with ondisk summary blocks.

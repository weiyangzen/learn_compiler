# Research: sources/linux/arch/arm/mm/cache-tauros3.h
## Purpose
This header defines Tauros3-specific register offsets and control bits used by the generic L2X0 driver to support Marvell’s Tauros3 cache-controller variant.

## Important APIs/Data Structures
- Register offsets: `TAUROS3_EVENT_CNT2_CFG`, `TAUROS3_EVENT_CNT2_VAL`, `TAUROS3_INV_ALL`, `TAUROS3_CLEAN_ALL`, `TAUROS3_AUX2_CTRL`.
- Feature bit: `TAUROS3_AUX2_CTRL_LINEFILL_BURST8_EN`.

## Control Flow
There is no executable control flow; the header is purely declarative. Its constants allow `cache-l2x0.c` to save and restore Tauros3 extra state and reason about Tauros3-specific prefetch/auxiliary control behavior.

## Dependencies
It depends only on the C preprocessor and include guards. Semantically it assumes a Tauros3 controller that is mostly PL310-compatible but adds registers beyond the base L2X0 register map.

## Integration Points
`cache-l2x0.c` includes this header and uses `TAUROS3_AUX2_CTRL` plus the Tauros3 event-counter offsets when instantiating the Tauros3 `l2c_init_data` variant. This header is not compiled into an object on its own.

## Risks
Because the constants describe MMIO register layout, any mismatch with actual hardware documentation would misprogram or mis-save controller state. The small scope reduces logic risk, but the file is on the critical path for Tauros3 bring-up.

## Test/Build Signals
The build signal is successful compilation of `cache-l2x0.c` with Tauros3 support. Runtime signal is indirect: Tauros3 initialization, saved-register restore, and any Tauros3-specific feature use must work correctly.

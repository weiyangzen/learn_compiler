# Research: sources/linux/drivers/clk/mediatek/clk-fhctl.h

## Purpose
This header defines the public FHCTL interface used by MediaTek PLL frequency-hopping support. It gives the rest of the subsystem a stable way to select register-layout variants, obtain the backend operations table, and initialize FHCTL hardware.

## Important APIs/Data Structures
The key declarations are `enum fhctl_variant`, `struct fhctl_offset`, `fhctl_get_offset_table()`, `fhctl_get_ops()`, and `fhctl_hw_init()`. The header also includes `clk-pllfh.h`, making it part of the contract between generic PLLFH data structures and the FHCTL backend.

## Control Flow
This header drives control flow indirectly: callers pick a variant enum, fetch the corresponding offset table, attach the operations table to an `mtk_fh` instance, and invoke hardware initialization as part of their probe path.

## Dependencies
It depends on `clk-pllfh.h` for the surrounding PLLFH types and on shared integer types like `u32`. The interface is intentionally small so platform code can consume FHCTL services without pulling in the backend implementation.

## Integration Points
Any MediaTek PLLFH-aware driver or helper that needs FHCTL-specific behavior includes this header. The variant enumeration is the bridge between per-SoC register layout knowledge and the common implementation in `clk-fhctl.c`.

## Risks
The abstraction is narrow, so misuse usually comes from supplying the wrong variant or partially initialized `mtk_fh` state rather than from the header itself. Because layout differences are encoded by enum choice, a wrong choice can produce valid-looking but incorrect register accesses.

## Test/Build Signals
The build signal is simple symbol and type consistency across FHCTL users. Runtime validation comes from successful FHCTL initialization and correct operation-table dispatch when spread-spectrum or hopping features are exercised.

# Research: sources/linux/drivers/clk/visconti/reset.h

## Purpose
This header defines the descriptor and runtime structures for Visconti reset controllers and declares the generic registration helper.

## Important APIs/Data Structures
- `struct visconti_reset_data` contains assert register offset, deassert register offset, and reset bit index.
- `struct visconti_reset` stores the framework device, regmap, descriptor array, and shared spinlock.
- Declares `visconti_reset_ops` and `visconti_register_reset_controller()`.

## Control Flow
- SoC-specific code builds a descriptor table and hands it to the generic registration helper.

## Dependencies
- Depends on the reset framework plus regmap and spinlock types via consumers.

## Integration Points
- Shared by `reset.c`, `clkc.h`, and `clkc-tmpv770x.c`.

## Risks
- The structure deliberately shares one spinlock across all reset operations; callers must ensure the chosen lock also coordinates with any coupled clock register access when needed.

## Test/Build Signals
- No direct tests.
- Build success depends on the declaration matching the implementation in `reset.c`.

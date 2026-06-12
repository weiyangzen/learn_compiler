# Research: sources/linux/drivers/clk/ux500/reset-prcc.h

## Purpose
This header defines the state container and init entry point for the U8500 PRCC reset controller.

## Important APIs/Data Structures
- `struct u8500_prcc_reset` bundles the registered `reset_controller_dev`, per-PRCC physical base addresses, and remapped virtual bases.
- `u8500_prcc_reset_init()` is the one exported setup function.

## Control Flow
- The structure is allocated and populated by higher-level init code before being passed to `u8500_prcc_reset_init()`.
- Runtime reset operations then use the stored arrays to reach the correct PRCC block.

## Dependencies
- Depends on reset framework types, MMIO types, and the `CLKRST_MAX` constant from `prcc.h` via inclusion order in consumers.

## Integration Points
- Consumed directly by `u8500_of_clk.c`, which allocates the structure and fills `phy_base[]`.
- Implemented by `reset-prcc.c`.

## Risks
- The header assumes consumers include `prcc.h` before using `CLKRST_MAX`; this coupling is implicit rather than enforced here.
- Lifetime is manual: the structure persists for the life of the platform after early init.

## Test/Build Signals
- No tests or build rules exist here.
- Build success depends on matching definition and declaration of `u8500_prcc_reset_init()`.

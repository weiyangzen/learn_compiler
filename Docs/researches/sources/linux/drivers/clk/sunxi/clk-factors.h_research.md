# Research: sources/linux/drivers/clk/sunxi/clk-factors.h

## Purpose
This header defines the shared data structures for the legacy SUNXI factor-clock subsystem.

## Important APIs/Data Structures
- `struct clk_factors_config` describes the bit positions and widths of N/K/M/P fields and optional `n_start`.
- `struct factors_request` carries requested or observed rates plus factor values and parent index.
- `struct factors_data` bundles the optional gate/mux metadata and the SoC-specific callbacks.
- `struct clk_factors` stores runtime state for a registered factor clock.
- Declares register/unregister helpers.

## Control Flow
- No executable logic here.
- The header’s callback types define the contract between generic factor-clock code and SoC-specific factor calculations.

## Dependencies
- Linux clock-provider and spinlock headers.

## Integration Points
- Included by `clk-factors.c` and legacy factor-based drivers such as `clk-mod0.c`.

## Risks
- The callback contract is powerful but implicit; incorrect `getter`/`recalc` implementations can satisfy the type system while violating the intended rate formula.

## Test/Build Signals
- Build signal is successful inclusion across legacy factor-clock users.
- Runtime signal is indirect through correct factor-clock registration and operation.

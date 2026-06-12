# Research: sources/linux/drivers/clk/sunxi-ng/ccu_mmc_timing.c

## Purpose
This file exposes the public SUNXI NG API for switching supported MMC clocks between old and new timing modes by toggling a CCU register bit.

## Important APIs/Data Structures
- `sunxi_ccu_set_mmc_timing_mode(struct clk *clk, bool new_mode)` sets or clears `CCU_MMC_NEW_TIMING_MODE`.
- `sunxi_ccu_get_mmc_timing_mode(struct clk *clk)` returns the current state of the same bit.
- Both functions downcast `struct clk` to `struct ccu_common` via `__clk_get_hw()` and `hw_to_ccu_common()`.

## Control Flow
- Both functions first verify that the target clock advertises `CCU_FEATURE_MMC_TIMING_SWITCH`; otherwise they return `-ENOTSUPP`.
- The setter takes the shared lock, updates the mode bit, and writes it back.
- The getter simply reads the register bit.

## Dependencies
- Linux clock-provider API and the public `<linux/clk/sunxi-ng.h>` header.
- Local `ccu_common.h`.

## Integration Points
- Intended for MMC clocks implemented with `ccu_mp_mmc_ops` and declared through `SUNXI_CCU_MP_MMC_WITH_MUX_GATE`.
- External MMC drivers can call this API to coordinate timing-mode changes with phase/rate selection.

## Risks
- The API trusts that the passed `struct clk *` actually belongs to a compatible SUNXI CCU clock class.
- Mode switching changes the effective output rate semantics, so callers must coordinate with rate programming and sampling-phase configuration.

## Test/Build Signals
- Build signal is successful export of both GPL symbols.
- Runtime signals are successful `0` returns on supported clocks, `-ENOTSUPP` on unsupported clocks, and matching effective-rate behavior in `ccu_mp_mmc_ops`.

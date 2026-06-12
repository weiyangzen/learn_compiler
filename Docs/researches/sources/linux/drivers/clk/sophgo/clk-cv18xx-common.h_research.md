# Research: sources/linux/drivers/clk/sophgo/clk-cv18xx-common.h

## Purpose
Defines the shared per-clock state and register-field helpers used across the CV18xx clock implementation.

## Important APIs/Data Structures
- `struct cv1800_clk_common` embeds `struct clk_hw` plus MMIO base, spinlock, and feature flags.
- `struct cv1800_clk_regbit` and `struct cv1800_clk_regfield` describe single-bit and bitfield register locations.
- Helper macros:
  - `CV1800_CLK_COMMON`
  - `CV1800_CLK_BIT`
  - `CV1800_CLK_REG`
  - `cv1800_clk_regfield_get()`
  - `cv1800_clk_regfield_set()`
- Function declarations for the common helper implementations.

## Control Flow
This header is declarative. Its macros let implementation files build static clock objects whose embedded `clk_hw.init` metadata and register descriptions are fully initialized at compile time, after which the top-level probe path fills in the runtime base address and lock.

## Dependencies
- `<linux/compiler.h>`, `<linux/clk-provider.h>`, and `<linux/bitfield.h>`.
- Consumed by both IP-style clock ops and PLL ops in the CV18xx driver family.

## Integration Points
- Core internal ABI for `clk-cv18xx-ip.c`, `clk-cv18xx-pll.c`, and `clk-cv1800.c`.
- Encodes whether divider fields are register-backed, fixed-initial-value, or feature-flag driven.

## Risks
- Macro-heavy initialization reduces boilerplate but makes wrong field widths or shifts easy to stamp across many clocks.
- The `features` field is lightly typed; misuse can blend framework flags with local semantics.

## Test/Build Signals
- Build signal: foundational header for all CV18xx clock objects.
- No tests or runtime logic live here; correctness is exercised indirectly through the compiled drivers.

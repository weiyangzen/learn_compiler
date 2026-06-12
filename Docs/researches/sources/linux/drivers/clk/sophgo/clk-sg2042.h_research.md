# Research: sources/linux/drivers/clk/sophgo/clk-sg2042.h

## Purpose
Defines the minimal shared provider container used by the SG2042 clock-controller source files.

## Important APIs/Data Structures
- `struct sg2042_clk_data` containing:
  - `void __iomem *iobase`
  - `struct clk_hw_onecell_data onecell_data`

## Control Flow
This is a declaration-only header. The SG2042 PLL, CLKGEN, and RPGATE drivers allocate `struct sg2042_clk_data`, fill its base pointer and onecell array, and pass it to helper functions that register clocks and publish providers.

## Dependencies
- `<linux/io.h>` and `<linux/clk-provider.h>`.
- Consumed by all SG2042 clock source files in this subset.

## Integration Points
- Provides a common layout so the three SG2042 drivers can share allocation and provider-registration patterns.
- Acts as the local internal contract for onecell provider construction.

## Risks
- The abstraction is intentionally thin, so each implementation must still enforce its own registration ordering and locking policy.
- Because `onecell_data` is a flexible-array-style payload, callers must size allocations correctly with `struct_size()`.

## Test/Build Signals
- Build signal: shared internal header for SG2042 clock drivers.
- No runtime logic or tests live here.

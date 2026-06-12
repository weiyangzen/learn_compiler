# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.h

## Purpose
This header defines the local exported-clock numbering for the A100 PRCM CCU driver and establishes the size of its onecell clock table.

## Important APIs/data structures
- It includes the public `sun50i-a100-r-ccu` clock and reset dt-bindings.
- Local defines include `CLK_R_CPUS`, `CLK_R_AHB`, and `CLK_R_APB2`.
- `CLK_NUMBER` is set to `CLK_R_AHB_BUS_RTC + 1`, which matches the highest slot used by the PRCM driver’s `hws[]` array.
- The comment noting that APB1 is exported except for `R_PIO` documents an intentional hole or external ownership boundary.

## Control flow
There is no executable logic. The header constrains how `ccu-sun50i-a100-r.c` indexes exported clocks and how many entries the generic onecell provider should expose.

## Dependencies
It depends on the A100 R-domain dt-binding headers for public IDs and reset numbers.

## Integration points
This header is consumed directly by the PRCM CCU driver. Its numbering feeds the device-tree clock-provider contract used by R-domain peripheral consumers.

## Risks
As with other small CCU headers, the risk is index drift rather than algorithmic failure. If the local constants or final count do not match the driver table, clock consumers may resolve the wrong slot or run off the declared onecell range.

## Test/build signals
There are no local tests. The main signals are correct compilation of the driver’s indexed initializers and successful runtime mapping from A100 R-domain device-tree IDs to registered clocks.

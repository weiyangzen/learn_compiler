# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-a23-a33.h

## Purpose
This header provides the shared clock-index namespace for the closely related A23 and A33 CCU drivers. It captures the common exported clock layout while allowing the `.c` files to diverge in implementation details such as extra blocks and notifier setup.

## Important APIs/Data Structures
- Clock index macros such as `CLK_PLL_CPUX`, `CLK_AHB1`, `CLK_DRAM`, and `CLK_MBUS` define the positions in the onecell clock export table.
- `CLK_NUMBER` defines the exported table size using `CLK_ATS + 1`.
- Included DT clock/reset binding headers provide the externally consumed ABI.

## Control Flow
- There is no runtime behavior.
- At compile time, both `ccu-sun8i-a23.c` and `ccu-sun8i-a33.c` include this header and populate their own `clk_hw_onecell_data` tables using the shared indices.

## Dependencies
- `dt-bindings/clock/sun8i-a23-a33-ccu.h`
- `dt-bindings/reset/sun8i-a23-a33-ccu.h`
- A23 and A33 CCU implementation files that rely on a shared export numbering scheme.

## Integration Points
- Establishes a stable ABI across the A23 and A33 CCU providers for client drivers requesting clocks or resets by binding index.
- Documents which PLL and module clocks are exported directly and which are exported by other blocks or intentionally omitted.

## Risks
- Because one header serves two implementation files, any A33-only or A23-only extension must be handled without breaking the shared numbering.
- Comments indicate exported or omitted clocks; if the implementation diverges more than the comments imply, the shared header can become misleading.
- `CLK_NUMBER` must remain aligned with the highest populated index in both drivers.

## Test/Build Signals
- Successful compilation of both A23 and A33 drivers against the shared constants is the primary build signal.
- Runtime validation is that both providers resolve the same binding indices to the expected clocks despite their small hardware differences.


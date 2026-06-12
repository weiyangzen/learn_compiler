# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun6i-a31.h

## Purpose
This header defines the local clock index namespace used by the A31 CCU driver. It bridges the generated/exported clock layout in `ccu-sun6i-a31.c` to the DT binding constants and tells the driver how large the exported `clk_hw_onecell_data` table must be.

## Important APIs/Data Structures
- Preprocessor constants such as `CLK_PLL_CPU`, `CLK_AXI`, `CLK_MBUS0`, and `CLK_MBUS1` assign stable indices to clocks exported by the CCU driver.
- `CLK_NUMBER` defines the one-past-the-end size of the exported clock table as `CLK_OUT_C + 1`.
- Included DT binding headers provide the externally visible ABI for clocks and resets.

## Control Flow
- There is no runtime logic in this header.
- Its effective control flow is compile-time only: the C driver includes it, then uses these constants to populate `sun6i_a31_hw_clks` and size-check the exported clock table.

## Dependencies
- `dt-bindings/clock/sun6i-a31-ccu.h`
- `dt-bindings/reset/sun6i-a31-ccu.h`
- Any source file that needs the A31-specific local indices, primarily `ccu-sun6i-a31.c`.

## Integration Points
- Aligns the CCU driver's internal `clk_hw` export table with the DT binding ABI used by client drivers.
- Documents which clocks are exported directly, which are skipped because another block exports them, and which clocks are not implemented locally.
- Serves as the shared contract between the clock driver and consumers indexing into the onecell provider.

## Risks
- Any mismatch between these indices and the order used in `sun6i_a31_hw_clks` would silently route consumers to the wrong clock.
- Comments note omitted or externally exported clocks; later additions must preserve index stability or intentionally extend only at the tail.
- `CLK_NUMBER` depends on the highest exported ID. If new IDs are added but `CLK_NUMBER` is not updated consistently, table sizing bugs become possible.

## Test/Build Signals
- Build success requires the DT binding headers to exist and the indices referenced in `ccu-sun6i-a31.c` to stay consistent.
- Runtime signal is indirect: consumers should resolve the expected clock when they request a binding-defined index from the A31 CCU provider.


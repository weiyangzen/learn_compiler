# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-r40.h

## Purpose
This header defines the exported clock numbering for the R40 main CCU driver. It captures the broader R40 clock tree, including SATA-related outputs, duplicated video 2x exports, bus clocks, DRAM, and final output clocks.

## Important APIs/Data Structures
- Clock ID macros such as `CLK_OSC_12M`, `CLK_PLL_PERIPH0_SATA`, `CLK_PLL_SATA_OUT`, `CLK_PLL_MIPI`, `CLK_AXI`, and `CLK_DRAM`.
- `CLK_NUMBER` sizes the export table as `CLK_OUTB + 1`.
- Included DT binding headers provide the public clock/reset ABI for R40 consumers.

## Control Flow
- No runtime behavior is present.
- The implementation file uses these constants to populate `sun8i_r40_hw_clks` and to align reset/clock exports with DT binding indices.

## Dependencies
- `dt-bindings/clock/sun8i-r40-ccu.h`
- `dt-bindings/reset/sun8i-r40-ccu.h`
- `ccu-sun8i-r40.c`

## Integration Points
- Serves as the numbering contract between the R40 CCU provider and its DT clients.
- Reflects R40-specific exports that do not exist on simpler sunxi SoCs, especially the SATA and additional video-related clock outputs.

## Risks
- The wider export surface makes index stability especially important; a numbering mistake here could affect many unrelated consumers.
- Comments about which PLLs are exported elsewhere or skipped must remain aligned with the implementation to avoid ABI confusion.

## Test/Build Signals
- Build validation is successful compilation of `ccu-sun8i-r40.c` with a `sun8i_r40_hw_clks` table sized by `CLK_NUMBER`.
- Runtime validation is indirect through correct binding-index resolution for R40 clock consumers.


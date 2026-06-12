# Research: sources/linux/include/linux/phy/phy-mipi-dphy.h

## Purpose
`phy-mipi-dphy.h` defines the timing configuration contract for MIPI D-PHY PHYs and declares helpers for deriving and validating default D-PHY timing values.

## Important APIs/Data Structures
- `struct phy_configure_opts_mipi_dphy` contains D-PHY timing fields such as `clk_miss`, `clk_post`, `clk_pre`, `clk_prepare`, `clk_settle`, `clk_term_en`, `clk_trail`, `clk_zero`, data-lane timing fields, turnaround timing, wakeup timing, high-speed and low-power clock rates, and active lane count.
- `phy_mipi_dphy_get_default_config()` derives a timing config from pixel clock, bits per pixel, and lane count.
- `phy_mipi_dphy_get_default_config_for_hsclk()` derives timing from an explicit HS clock rate and lane count.
- `phy_mipi_dphy_config_validate()` validates a populated timing configuration.

## Control Flow
Display or camera drivers either fill timings directly or request default timings from the helper functions, then call validation and pass the structure through generic PHY configuration. The PHY provider programs transmitter/receiver timing registers according to the fields.

## Dependencies
The header relies on kernel scalar types available through includers and is included into the generic PHY configuration union.

## Integration Points
It integrates MIPI DSI/CSI host drivers with D-PHY providers. The helper declarations provide a shared calculation path so consumers and providers can avoid duplicating MIPI timing formulas.

## Risks
D-PHY timings are tightly constrained; invalid units or rates can prevent link bring-up or cause intermittent display/camera failures. The header records timing limits in comments but enforcement depends on helper implementation and provider validation. Lane count and HS clock must match the protocol controller configuration.

## Test/Build Signals
Build signals include DSI/CSI and generic PHY users. Runtime signals include successful DSI panel enable, CSI capture, validation failures for invalid timing values, and stable operation across lane counts and pixel/HS clock rates.

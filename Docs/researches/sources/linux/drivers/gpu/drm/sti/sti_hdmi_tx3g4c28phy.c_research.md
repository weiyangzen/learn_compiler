# Research: sources/linux/drivers/gpu/drm/sti/sti_hdmi_tx3g4c28phy.c

## Purpose
`sti_hdmi_tx3g4c28phy.c` implements start/stop operations for the TX3G4C28 HDMI PHY macrocell. It chooses PLL divider values from pixel clock ranges, powers/configures the serializer, waits for PLL lock/unlock events, and exposes those operations through `tx3g4c28phy_ops`.

## Important APIs/Data Structures
`struct plldividers_s` maps input clock ranges to IDF/ODF values. `plldividers[]` covers up to 340 MHz. `hdmiphy_config[]` provides serializer tuning by TMDS frequency range. Main functions are `sti_hdmi_tx3g4c28phy_start()` and `sti_hdmi_tx3g4c28phy_stop()`.

## Control Flow
Start derives `ckpxpll` from `hdmi->mode.clock`, finds matching PLL dividers, rejects unsupported ranges, constructs PLL config with fixed NDIV 40 plus IDF/ODF, writes `HDMI_SRZ_PLL_CFG`, waits for the main HDMI IRQ path to report an event, checks `HDMI_STA_DLL_LCK`, builds serializer config, applies frequency-specific tuning if present, and returns success. Stop clears serializer/PLL configuration, waits for an event, and reports an error if the lock bit remains set.

## Dependencies
It depends on `sti_hdmi.h` for `struct sti_hdmi`, register helpers, waitqueue state, mode clock, and HDMI status bits. It uses DRM logging and Linux bit/wait macros via included headers.

## Integration Points
`sti_hdmi.c` selects `tx3g4c28phy_ops` from OF match data and calls `start()` during bridge pre-enable and `stop()` during disable. PLL lock events are delivered by HDMI interrupt handling.

## Risks
The start path assumes 24-bit color with no pixel repetition. Wait timeout return values are not inspected directly; lock state is checked after waiting. Frequencies at exact upper bounds depend on half-open divider ranges except the serializer config table uses inclusive comparisons.

## Test/Build Signals
Runtime signals include successful PLL lock for each supported pixel-clock range, debug logs with PLL/serializer config, no lock remaining after stop, and HDMI bridge enable succeeding only when `start()` returns true.

# Research: sources/linux/include/drm/display/drm_scdc_helper.h

## Purpose
This header declares helper functions for reading and writing HDMI SCDC registers and for toggling connector-level scrambling and high-TMDS clock-ratio state.

## Important APIs/data structures
- `drm_scdc_read()` and `drm_scdc_write()` perform block SCDC register access over an I2C adapter.
- Inline `drm_scdc_readb()` and `drm_scdc_writeb()` wrap single-byte register access.
- `drm_scdc_get_scrambling_status()` reads scrambling status through a DRM connector.
- `drm_scdc_set_scrambling()` enables/disables scrambling.
- `drm_scdc_set_high_tmds_clock_ratio()` sets or clears the high TMDS bit-clock ratio.

## Control flow
Drivers use raw read/write helpers for direct SCDC transactions or connector-level helpers during HDMI mode enable/disable. For high-rate modes, a typical sequence sets high TMDS ratio and enables scrambling; status can then be queried from the sink.

## Dependencies
It includes Linux types and `drm_scdc.h`, and forward declares DRM connector and I2C adapter types. The implementation depends on DDC/I2C access through the connector or supplied adapter.

## Integration points
HDMI bridge and encoder drivers use this helper with connector mode validation and high-rate HDMI 2.0 setup. DW HDMI exposes a high-TMDS helper that depends on equivalent SCDC behavior.

## Risks
Single-byte helpers return the raw block helper result, so callers must observe the documented zero-or-negative convention. SCDC writes can fail if the sink lacks SCDC or DDC is unavailable. Scrambling and TMDS ratio must be coordinated with source hardware programming to avoid link loss.

## Test/build signals
Build signals include HDMI drivers compiling with SCDC helpers. Runtime signals include successful I2C SCDC access, scrambling status matching requests, stable high-rate HDMI modes, and graceful failure on non-SCDC sinks.

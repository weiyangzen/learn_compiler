# Research: sources/linux/drivers/gpu/drm/gma500/cdv_intel_crt.c

## Purpose
This file implements the Cedarview analog VGA connector and DAC encoder.

## Important APIs/Data Structures
The public entry point is `cdv_intel_crt_init()`. Connector callbacks handle detect, fill modes, destroy, and property set. Encoder helper callbacks handle DPMS, prepare, commit, and mode set. It uses `gma_connector`, `gma_encoder`, and a DDC `gma_i2c_chan` on GPIOA.

## Control Flow
Initialization allocates encoder and connector wrappers, creates the CRT DDC bus, initializes a VGA connector with DDC, initializes a DAC encoder, attaches them, marks output type `INTEL_OUTPUT_ANALOG`, and installs helper callbacks. Detection performs Cedarview CRT hotplug force-detect twice, checks monitor status, clears interrupt status, and restores hotplug enable bits. Mode setting clears DPLL UDI multiplier bits, sets sync polarities, selects pipe A or B in ADPA, and writes ADPA. DPMS toggles DAC and sync-disable bits.

## Dependencies
Depends on DRM simple encoder, connector helper APIs, GMA I2C, common GMA encoder helpers, psb register macros, jiffies/msleep polling, and I/O register access macros.

## Integration Points
Called from `cdv_output_init()`. `psb_setup_outputs()` later assigns possible CRTCs and clone masks based on `INTEL_OUTPUT_ANALOG`. Mode detection feeds DRM connector probing through DDC and hotplug status.

## Risks
Hotplug detection actively manipulates shared `PORT_HOTPLUG_EN` and may race if hotplug handling changes without locking. The property setter is a stub returning success, so unsupported property writes may appear accepted. Mode validation caps clocks at 355 MHz and rejects doublescan only, leaving other analog limitations to shared mode setting.

## Test/Build Signals
Runtime signals include VGA connector creation, DDC mode reads, reliable connect/disconnect detection, DPMS state changes on ADPA, and successful modes from 20 MHz through 355 MHz. Build signal is linkage with GMA I2C helpers.

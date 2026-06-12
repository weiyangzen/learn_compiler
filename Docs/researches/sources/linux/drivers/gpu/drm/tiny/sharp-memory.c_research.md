# Research: sources/linux/drivers/gpu/drm/tiny/sharp-memory.c

## Purpose
`sharp-memory.c` implements a DRM SPI driver for Sharp Memory LCD panels. These displays keep pixel state in-panel and require line-oriented SPI updates plus periodic VCOM toggling to avoid DC bias.

## Important APIs/Data Structures
`struct sharp_memory_device` embeds DRM KMS objects, SPI device, selected fixed mode, optional enable GPIO, software/PWM VCOM resources, current VCOM bit, transmit buffer geometry, and a mutex for SPI buffer access. `sharp_memory_spi_write()` reverses bit order for every outgoing byte before SPI transfer. Update helpers build mode bytes, line addresses, mono framebuffer data, maintain-display packets, and clear-display packets.

## Control Flow
Probe sets up SPI, coerces DMA mask if needed, allocates DRM state, initializes mode config, obtains optional enable GPIO, selects mode from OF/SPI match data, computes pitch and transmit buffer size, initializes VCOM mode from `sharp,vcom-mode`, creates the KMS pipeline, enables damage clips, registers DRM, and starts clients. Software VCOM starts a kthread that toggles `vcom` and sends maintain packets every second. Plane updates merge damage, expand updates to full lines, convert XRGB8888 to mono, and write the full transmit buffer under mutex. CRTC enable/disable clear the display and toggle the optional enable GPIO.

## Dependencies
The driver depends on SPI, DRM DMA GEM and shadow helpers, mono format conversion, optional GPIO, optional PWM, kthreads for software VCOM, and match data that points directly to fixed `drm_display_mode` structures.

## Integration Points
OF and SPI IDs cover many Sharp models including LS010, LS011, LS012, LS013, LS018, LS027, LS032, and LS044 variants. The required `sharp,vcom-mode` property selects `software`, `external`, or `pwm`. The connector is SPI with a model-fixed mode.

## Risks
The bit-reversal write helper mutates the transmit buffer in place, so repeated use relies on later buffer reconstruction for update/clear/maintain messages. Software VCOM shares SPI and `tx_buffer` with updates; the mutex is essential. If `sharp,vcom-mode` is missing or invalid probe fails. PWM VCOM setup can fail independently of display SPI setup. Damage is line-granular, not pixel-granular.

## Test/Build Signals
Signals include successful mode match from DT/SPI ID, valid VCOM mode initialization, kthread activity or PWM enable for VCOM, correct mono line updates, display clear on enable/disable, and kthread/PWM cleanup on remove.

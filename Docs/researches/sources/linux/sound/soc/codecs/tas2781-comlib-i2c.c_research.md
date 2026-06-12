# Research: sources/linux/sound/soc/codecs/tas2781-comlib-i2c.c

## Purpose

`tas2781-comlib-i2c.c` provides I2C-specific common helpers for TAS2563/TAS2781-style multi-amplifier drivers. It manages a shared regmap over multiple I2C addresses, channel/book switching, update_bits access, allocation/init, reset, volume get/put helpers, and asynchronous firmware request startup.

## Important APIs and Data Structures

- `tasdevice_ranges[]` and `tasdevice_regmap` define an 8-bit, 128-register page-window regmap up to 256 pages.
- `tasdevice_change_chn_book()` switches the active I2C client address and book register for a channel.
- Exported APIs include `tasdev_chn_switch()`, `tasdevice_dev_update_bits()`, `tasdevice_kzalloc()`, `tasdevice_init()`, `tasdevice_amp_putvol()`, `tasdevice_amp_getvol()`, `tasdevice_digital_getvol()`, `tasdevice_digital_putvol()`, `tasdevice_reset()`, and `tascodec_init()`.
- `tasdevice_clamp()` normalizes user volume values against max and invert semantics.
- `tascodec_init()` starts `request_firmware_nowait()` while holding `codec_lock`.

## Control Flow

Client drivers allocate state with `tasdevice_kzalloc()`, then call `tasdevice_init()` to initialize the I2C regmap, set callback function pointers, initialize each channel's current book to invalid, and initialize the codec mutex. Register access first switches to the requested channel/book and then performs regmap operations through the shared client/regmap.

Reset either toggles the optional reset GPIO or writes software reset to each device. Volume put/get helpers iterate across active devices or digital controls, clamp values, and write/read the configured register fields through exported common accessors. `tascodec_init()` stores codec context, marks firmware state pending, and starts asynchronous firmware loading using the supplied callback.

## Dependencies

The file depends on I2C, regmap, GPIO descriptors, firmware loading, interrupts/OF headers, ASoC headers, `sound/tas2781.h`, and `sound/tas2781-comlib-i2c.h`. It relies on common `struct tasdevice_priv` and channel/device definitions from the public TAS2781 header.

## Integration Points

ASoC or HDA TAS2781-family drivers use these exported helpers to allocate/init common state, perform register updates, reset hardware, implement ALSA volume controls, and launch firmware parsing. The shared regmap assumes all devices are reachable by changing the `i2c_client` address.

## Risks

Mutating `client->addr` for channel switching is central and must be serialized by callers where concurrent access is possible. Because all devices share one regmap, page cache assumptions are deliberately cleared on channel switch. Asynchronous firmware loading holds/release codec locking around state setup, so callback ordering with component probe is important.

## Test and Build Signals

Build signals include successful compilation/export resolution with I2C, regmap, firmware, GPIO, and TAS2781 common headers. Runtime signals include channel switching to all configured addresses, book/page writes succeeding, reset reaching every channel, volume controls updating the intended registers, and firmware callback running after `request_firmware_nowait()`.

# Research: sources/linux/drivers/media/pci/saa7164/saa7164-api.c

## Purpose

This file is the high-level firmware API layer for the SAA7164 bridge. It translates driver state and V4L2/DVB concepts into firmware command transactions, configures encoder, audio, mux, VBI, DIF, GPIO, EEPROM, virtual I2C, firmware debug, and descriptor enumeration behavior, and caches firmware-reported topology into per-port structures.

## Important APIs and data structures

- `saa7164_cmd_send()` is the central dependency used by almost every API wrapper.
- Firmware command payloads include `tmFwInfoStruct`, `tmComResDebug*`, `tmComResProbeCommit`, encoder bitrate/aspect/GOP structs, audio defaults, tuner standard structs, GPIO structs, and descriptor headers.
- Port configuration functions cache DMA register offsets into `struct saa7164_port` fields such as `bufcounter`, `pitch`, `bufsize`, `bufoffset`, `bufptr32l`, `bufptr32h`, and `bufptr64`.
- `saa7164_api_dump_subdevs()` parses descriptor buffers and fills port topology such as `hwcfg`, `tunerunit`, `vidproc`, `audfeat`, `encunit`, `ifunit`, and VBI format data.
- Virtual I2C wrappers `saa7164_api_i2c_read()` and `saa7164_api_i2c_write()` map kernel I2C operations onto firmware `EXU_REGISTER_ACCESS_CONTROL`.

## Control flow

Most functions build a small command payload, call `saa7164_cmd_send()` with a unit ID, command (`GET_CUR`, `SET_CUR`, `GET_LEN`, etc.), control selector, payload size, and buffer, then map `SAA_OK` to success or log firmware errors.

Encoder setup flows through `saa7164_api_set_encoder()`: choose profile from stream type, set profile, set video/audio bitrate controls, set aspect ratio, and set GOP size. User controls read/write processing unit controls for brightness, contrast, hue, saturation, and sharpness. Video mux switching mutes audio, sets video selector, sets audio selector, then unmutes.

Descriptor enumeration flows through `saa7164_api_enum_subdevs()`: get total descriptor length, allocate a buffer, fetch descriptors, optionally hex dump them, and parse them in `saa7164_api_dump_subdevs()`. The parser walks variable-length descriptor records, tracks current path, assigns TS/encoder/VBI ports based on path and format subtype, and caches unit descriptors for later commands.

Virtual I2C read/write uses board metadata helpers to translate bus address to firmware unit ID and register length. It then formats the firmware register-access buffer and issues `GET_CUR` or `SET_CUR`.

## Dependencies

The file includes `saa7164.h` and relies on command transport from `saa7164-cmd.c`, bus/ring behavior from `saa7164-bus.c`, board unit mapping from `saa7164-cards.c`, and per-port/device structures declared in the shared header. It uses Linux wait/slab APIs, V4L2 standard constants, and firmware descriptor/control constants.

## Integration points

- Called by core/firmware/encoder/VBI/DVB/I2C paths to configure device state after firmware load.
- Supplies the backend for virtual I2C buses used by tuner and demod subdrivers.
- `saa7164_api_read_eeprom()` feeds board setup and Hauppauge EEPROM parsing.
- GPIO helpers are used by board setup to reset demodulators.
- Descriptor parsing connects firmware topology to later DMA buffer setup and port transitions.

## Risks

- Several payload buffers are fixed at 256 bytes; callers must keep data lengths within protocol assumptions.
- Descriptor parsing trusts firmware-provided lengths enough to walk the buffer; malformed descriptors could misconfigure ports.
- `saa7164_api_initialize_dif()` appears to configure DIF only when it finds a companion port and returns `-EINVAL` otherwise, so callers must handle unsupported port types.
- Firmware failures are often logged but later commands may continue, which can leave partially configured encoder/audio/mux state.
- Virtual I2C depends on accurate board unit metadata; wrong unit IDs or register lengths break all tunneled tuner/demod access.

## Test/build signals

Build signals include successful compilation with all firmware payload types and constants from `saa7164.h`. Runtime signals include firmware version reads, descriptor enumeration, port register offsets populated, successful encoder get/set, mux switching, EEPROM reads, virtual I2C transactions to tuners/demods, GPIO reset commands, and absence of command timeout/error logs.

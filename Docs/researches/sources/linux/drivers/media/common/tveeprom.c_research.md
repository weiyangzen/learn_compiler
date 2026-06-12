# Research: sources/linux/drivers/media/common/tveeprom.c

## Purpose
`tveeprom.c` decodes Hauppauge analog TV card EEPROM contents into a generic `struct tveeprom`. It identifies tuner models, supported TV standards, radio/IR/MAC presence, audio processors, video decoders, model/revision, and serial data, and provides a generic I2C EEPROM read helper.

## Important APIs/Data Structures
Exported functions are `tveeprom_hauppauge_analog(struct tveeprom *tvee, unsigned char *eeprom_data)` and `tveeprom_read(struct i2c_client *c, unsigned char *eedata, int len)`. Large static lookup tables map Hauppauge tuner ids to V4L2 tuner constants/names, tuner-format bits to V4L2 standards, audio processor ids to `TVEEPROM_AUDPROC_*`, and decoder ids to names. `hasRadioTuner()` is a compatibility helper for tuner ids that imply radio support.

## Control Flow
The decoder clears the output structure, chooses a start offset based on known EEPROM signatures, then walks tagged packets until an end/checksum marker or data exhaustion. For recognized tags it extracts tuner, format, radio, IR, audio, video, model, revision, serial, and MAC fields. After parsing, it derives a revision string, reconciles radio presence with tuner type, maps tuner/audio ids through lookup tables, accumulates V4L2 standard masks, and logs a summary. `tveeprom_read()` writes EEPROM offset zero via I2C, reads the requested length, dumps debug bytes, and returns zero or `-1`.

## Dependencies
The file depends on Linux module, errno, kernel, types, I2C, V4L2, tuner, `media/tveeprom.h`, and `media/v4l2-common.h`. It uses V4L2 standard masks, tuner constants, audio-processor constants, I2C master send/receive helpers, and kernel logging.

## Integration Points
Analog capture drivers call `tveeprom_read()` to retrieve EEPROM bytes and `tveeprom_hauppauge_analog()` to populate driver configuration. The populated `struct tveeprom` feeds tuner setup, video decoder setup, radio/IR capability decisions, and MAC-address handling for supported boards.

## Risks
The parser trusts tag lengths enough to index within a 256-byte array, so malformed EEPROM data can produce incorrect fields or early aborts. Some legacy fields are inferred from vendor knowledge and may be ambiguous across board families. A duplicated shift in the tag `0x01` serial-number calculation appears suspicious and should be preserved unless validated against hardware data. `tveeprom_read()` returns `-1` rather than a standard negative errno, matching legacy behavior but reducing diagnostic precision.

## Test/Build Signals
Build signals include exported symbols resolving for analog TV drivers and lookup tables compiling with current tuner/audio constants. Runtime signals include successful I2C read of the expected EEPROM length, no "bad packet header" warnings for known boards, correct model/revision/tuner/standard logs, expected radio/IR flags, and stable decoding against known Hauppauge EEPROM dumps.

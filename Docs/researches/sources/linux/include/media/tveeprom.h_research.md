# Research: sources/linux/include/media/tveeprom.h

## Purpose
Declares Hauppauge TV EEPROM parsing structures and read/parse helper APIs.

## Important APIs/Data Structures
- enum tveeprom_audio_processor identifies none, internal, MSP, or other audio processor.
- struct tveeprom stores parsed radio/IR/MAC presence, tuner types/formats/models, audio and decoder processor IDs, model/revision/serial, revision string, and MAC address.
- tveeprom_hauppauge_analog() parses a 256-byte EEPROM image into struct tveeprom.
- tveeprom_read() reads EEPROM bytes through an I2C client.

## Control Flow
Drivers read EEPROM data over I2C, parse it into struct tveeprom, then use the populated fields to configure tuners, IR, audio, MAC address, and board identity.

## Dependencies
- uapi/linux/if_ether.h for ETH_ALEN.
- struct i2c_client and V4L2/tuner constants are expected by consumers/implementation.

## Integration Points
- Used by Hauppauge analog capture drivers and board detection paths.
- Tuner fields reference TUNER_* IDs from tuner.h and V4L2_STD_* format masks.

## Risks
- Parser expects at least 256 bytes for full Hauppauge analog parsing.
- has_ir and has_MAC_address encode tri-state/bitfield semantics, not simple booleans.
- EEPROM contents may be absent or malformed and must not be blindly trusted.

## Test/Build Signals
Build Hauppauge drivers and test EEPROM read length handling, parse results for known boards, tuner/audio/IR configuration, and MAC extraction.

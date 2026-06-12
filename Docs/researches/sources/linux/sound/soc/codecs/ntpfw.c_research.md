# Research: sources/linux/sound/soc/codecs/ntpfw.c

## Purpose
This file provides a shared firmware loader for Neofidelity amplifiers. It validates a compact firmware container and sends its chunks to an amplifier over I2C.

## Important APIs/Data Structures
The exported API is `ntpfw_load(struct i2c_client *i2c, const char *name, u32 magic)`. The private on-disk format is `struct ntpfw_header` containing a big-endian 32-bit magic, followed by repeated `struct ntpfw_chunk` records with big-endian 16-bit payload length, one-byte transfer step, and data bytes. Valid chunk steps are 2 or 5 bytes.

## Control Flow
`ntpfw_load()` calls `request_firmware()`, validates total size and magic with `ntpfw_verify()`, then iterates over chunks after the header. Each chunk is checked by `ntpfw_verify_chunk()` for minimum size, allowed step, bounded length, and length divisibility by step. `ntpfw_send_chunk()` walks chunk data in `step` increments and calls `i2c_master_send()` for each transfer. Firmware is always released before returning.

## Dependencies
The implementation depends on Linux firmware loading, I2C, module support, endian conversion helpers, and device logging. It includes `ntpfw.h` for the public declaration.

## Integration Points
Codec drivers such as `ntp8835.c` and `ntp8918.c` call `ntpfw_load()` with model-specific firmware names and magic values. The function is exported with `EXPORT_SYMBOL_GPL`, so other GPL kernel modules can reuse the same container protocol.

## Risks
The parser trusts chunk headers after basic size checks. If a chunk length equals the leftover header-plus-data size rather than just payload bounds, the subsequent pointer advance subtracts `length + sizeof(*chunk)` and can underflow if validation is wrong; the current code rejects only `chunk_size > buf_size`, not `chunk_size + sizeof(*chunk) > buf_size`. Partial positive I2C sends are converted to `-EIO`, while negative errors pass through. Only step sizes 2 and 5 are supported.

## Test/Build Signals
Build signals are `EXPORT_SYMBOL_GPL(ntpfw_load)` and module metadata. Runtime signals include `request_firmware` warnings, invalid magic and chunk diagnostics, and `I2C send failed` messages.

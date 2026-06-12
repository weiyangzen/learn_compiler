# Research: sources/linux/include/linux/soundcard.h

## Purpose
This header wraps the legacy OSS soundcard UAPI header and adds an in-kernel native-endian sample-format alias.

## Important APIs/data structures
It includes `uapi/linux/soundcard.h` and defines `AFMT_S16_NE` to either `AFMT_S16_BE` or `AFMT_S16_LE` depending on compile-time byte order.

## Control flow
There is no runtime control flow. Preprocessor conditionals select the native-endian format constant at build time and emit an error if byte order is not known.

## Dependencies
It depends on `asm/byteorder.h` and the OSS UAPI soundcard definitions.

## Integration points
Legacy OSS drivers and compatibility code include this file to use UAPI soundcard constants while referring to native-endian 16-bit samples portably.

## Risks
Unsupported or misdetected byte order stops compilation. This header exposes legacy OSS interfaces, so consumers must be careful about ABI compatibility.

## Test/build signals
Build signals are successful endian selection on big-endian and little-endian architectures. There is no direct runtime behavior.

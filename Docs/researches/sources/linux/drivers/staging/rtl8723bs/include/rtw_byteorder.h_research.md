# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_byteorder.h

## Purpose
Selects Linux byteorder helpers based on build endianness for use by Realtek bitfield and frame macros.

## Important APIs/Data Structures
Includes `<linux/byteorder/little_endian.h>` when `__LITTLE_ENDIAN` is defined, otherwise includes `<linux/byteorder/big_endian.h>`.

## Control Flow
No runtime flow. Preprocessor selection exposes endian conversion primitives to later headers.

## Dependencies
Depends on the compiler/kernel defining `__LITTLE_ENDIAN` or using the big-endian fallback. Relates to descriptor macros and frame-field access in `wifi.h`, `rtl8723b_xmit.h`, and security PN layout.

## Integration Points
Supports all headers that use `cpu_to_le16`, `le16_to_cpu`, `__le16`, `__le32`, and little-endian bit manipulation.

## Risks
Incorrect endianness selection breaks frame-control parsing, descriptor access, and PN byte ordering. The fallback assumes non-little-endian means big-endian.

## Test/Build Signals
Build on the target architecture and runtime packet parsing/TX descriptor behavior are the practical signals. Cross-endian build coverage would catch many issues.

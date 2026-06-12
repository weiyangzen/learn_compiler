# Research: sources/linux/include/uapi/linux/cycx_cfm.h

## Purpose
This header defines the Cyclades Cyclom 2X WAN firmware module format and firmware loader command constants.

## Important APIs/Data Structures
Constants include CFM version/signature, maximum image and description sizes, load buffer size, firmware commands such as `GEN_SET_SEG`, `GEN_BOOT_DAT`, `GEN_START`, and adapter identifiers. `struct cycx_fw_info` describes firmware ID, version, supported adapter, memory, offsets, and code/data sizes. `struct cycx_firmware` models the firmware file with signature, checksum, description, info, and variable image. `struct cycx_fw_header` summarizes reset, data, and code sizes.

## Control Flow
Firmware-loading code validates the file signature/version/checksum, reads metadata and image sections, uses offsets and sizes to transfer reset/data/code payloads, then sends boot commands to start the board.

## Dependencies
The header is standalone.

## Integration Points
It integrates Cyclom 2X WAN link driver firmware loading, firmware packaging tools, and board initialization code.

## Risks
Firmware image sizes and offsets are trusted ABI fields and must be validated against `CFM_IMAGE_SIZE` and actual file length. Adapter IDs include unsupported 8X/16X constants, but comments state only 2X is supported.

## Test/Build Signals
Build signals are driver or loader compilation. Runtime signals include accepted CFM signature/version, checksum success, correct code/data transfer sizes, and board start after firmware load.

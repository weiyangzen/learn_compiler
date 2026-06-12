# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_fw_hdr.h

## Purpose
`bnxt_fw_hdr.h` describes legacy Broadcom firmware binary and microcode trailer formats consumed by firmware flashing code. It provides signatures, supported family/code/media enumerations, and on-disk structures needed to identify and validate firmware images.

## Important APIs/Data Structures
- `BNXT_FIRMWARE_BIN_SIGNATURE` identifies the main firmware binary header.
- `BNXT_UCODE_TRAILER_SIGNATURE` identifies the microcode or pre-boot trailer at the end of an image.
- `enum SUPPORTED_FAMILY`, `enum SUPPORTED_CODE`, and `enum SUPPORTED_MEDIA` classify the device family, firmware component type, and supported media.
- `struct bnxt_fw_header` contains signature, flags, code type, device family, media type, a 16-byte version string, and version number bytes.
- `struct bnxt_ucode_trailer` contains RSA signature bytes, flags, version metadata, directory type, trailer length, trailer signature, and CRC-32 checksum.

## Control Flow
- This file is declarative and has no executable control flow.
- Runtime control flow appears in firmware flashing code that inspects these signatures and structures to decide whether an uploaded object is a supported firmware binary, a microcode image with trailer metadata, or an invalid file.

## Dependencies
- The structures use fixed-width Linux/endian types such as `u8`, `__le16`, and `__le32`.
- Consumers must perform endian conversion for multi-byte fields before comparing or using them.

## Integration Points
- Firmware update paths in `bnxt_ethtool.c` include this format information when validating image signatures and extracting directory type/version information.
- NVM directory definitions in `bnxt_nvm_defs.h` complement the trailer's `dir_type` field by naming the target NVM component.

## Risks
- These are binary ABI structures; changing field order, width, or alignment would break parsing of existing firmware files.
- The enums include older/deprecated code families, so consumers must not assume enum coverage implies that every listed firmware type is currently flashable on a given adapter.
- Trailer parsing must validate signature, length, and checksum before trusting embedded directory type or version data.

## Test/Build Signals
- Build validation is mostly type-level: firmware parsing code must compile against these structure definitions.
- Runtime validation is firmware flashing behavior: images with valid headers/trailers should be accepted for compatible devices, while bad signatures, bad CRC, or incompatible directory types should fail before NVM modification.

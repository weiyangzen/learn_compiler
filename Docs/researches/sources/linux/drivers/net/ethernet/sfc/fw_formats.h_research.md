# Research: sources/linux/drivers/net/ethernet/sfc/fw_formats.h

## Purpose
Defines firmware image header/trailer offsets, field lengths, magic values, versions, and minimum lengths used to recognize SFC/AMD firmware update formats.

## Important APIs/data structures
- EF10 reflash constants describe magic, version, firmware type/subtype, payload size, header length, and trailer CRC.
- EF100 SmartNIC image constants describe magic/version/header length, partition type/subtype, payload size, CRC, and minimum header length.
- EF100 SmartNIC bundle constants describe magic/version, bundle type/subtype, length, CRC, and total header length.
- No functions or structs are declared; consumers use offset/length macros to parse byte buffers.

## Control flow
The header contains no executable flow. Its comments explain that consumers should not rely on magic number alone because formats can collide at different offsets and signed package wrappers can prepend data. Recognition is expected to scan for candidate headers and validate checksums.

## Dependencies
- No external includes are required.
- Depends conceptually on firmware management code that reads byte arrays and applies these offsets.

## Integration points
- Firmware update or ethtool flash code can use these constants to identify EF10 reflash, EF100 SmartNIC image, and EF100 SmartNIC bundle payloads.
- Type/subtype constants help map a package to firmware partitions such as boot ROM or bundle.

## Risks
- The comments state that source-of-truth layout documents are not externally available, so the driver-local constants must be maintained carefully.
- Magic numbers are insufficient for recognition; consumers that ignore CRC/checksum validation can misidentify data.
- Offset/length macros assume little-endian field extraction by the caller where appropriate; this header does not provide parsing helpers.

## Test/build signals
- Build coverage is limited to consumers including the header.
- Functional tests should feed known-good and malformed firmware images through the recognizer and verify magic/version/length/CRC handling.

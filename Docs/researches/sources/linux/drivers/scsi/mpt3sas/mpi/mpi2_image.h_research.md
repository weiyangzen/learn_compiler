# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_image.h

## Purpose
`mpi2_image.h` defines firmware-image and component-image metadata formats for MPI 2.x controllers. It describes the fixed firmware image header, MPI 2.6 component image header, extended image headers, flash layout data, supported-device tables, initialization image footer, and encrypted hash records.

The file is used by firmware validation, flashing, package parsing, and component discovery code. It does not implement parsing logic itself; it supplies exact on-image structures, offsets, signatures, type IDs, and algorithm constants.

## Important APIs/Data Structures
- `MPI2_FW_IMAGE_HEADER` is the classic 0x100-byte firmware image header. It carries signature words, MPI/FW/NVDATA/package versions, vendor/product IDs, protocol flags, IOC capabilities, image size, next-image offset, checksum, boot flags, and human-readable version/vendor/package names.
- `MPI2_FW_HEADER_SIGNATURE*`, `MPI26_FW_HEADER_SIGNATURE*`, and related offset macros are used to validate the image header and distinguish MPI 2.0 from MPI 2.6-style images and architecture variants.
- Product ID masks such as `MPI2_FW_HEADER_PID_TYPE_MASK`, `MPI2_FW_HEADER_PID_PROD_MASK`, and family constants identify SAS controller families supported by an image.
- `MPI26_HASH_EXCLUSION_FORMAT` and `MPI26_COMPONENT_IMAGE_HEADER` define the MPI 2.6 component image header, including load/start addresses, flash offsets, version/build string offsets, CRC, compression flag, secondary flash offset, RMC/FW/NVDATA versions, hash exclusion ranges, and next-image chaining.
- `MPI26_IMAGE_HEADER_SIG1_*` values identify component categories such as application, CBB, manufacturing, BIOS, HII, CPLD, SPD, NVDATA, PBLP, and coredump.
- `MPI2_EXT_IMAGE_HEADER` is a generic 0x40-byte extended image header with image type, checksum, image size, next offset, package version, and identify string.
- `MPI2_EXT_IMAGE_TYPE_*` values classify extended image payloads: firmware, NVDATA, bootloader, initialization, flash layout, supported devices, MegaRAID, encrypted hash, RDE, PBLP, and product-specific ranges.
- `MPI2_FLASH_LAYOUT_DATA`, `MPI2_FLASH_LAYOUT`, and `MPI2_FLASH_REGION` describe flash-size and region maps; `MPI2_FLASH_REGION_*` values name firmware, BIOS, NVDATA, backup, manufacturing, SBR, HII, CPLD, PSOC, and coredump regions.
- `MPI2_SUPPORTED_DEVICES_DATA` and `MPI2_SUPPORTED_DEVICE` encode supported PCI vendor/device IDs, masks, and revision ranges.
- `MPI2_INIT_IMAGE_FOOTER` defines the initialization image trailer with boot flags, image size, signatures, and reset vector.
- `MPI25_ENCRYPTED_HASH_ENTRY` and `MPI25_ENCRYPTED_HASH_DATA` describe encrypted hash payloads, including hash image type, hash algorithm, encryption algorithm, and flexible hash words.

## Control Flow
The intended parser flow is implied by offset and signature constants:

1. Read the first 0x100 bytes as `MPI2_FW_IMAGE_HEADER` or `MPI26_COMPONENT_IMAGE_HEADER`.
2. Validate signature fields using the appropriate MPI 2.0 or MPI 2.6 signature constants.
3. Use `ImageSize`, `HeaderSize`, `Checksum`/`Crc`, and `NextImageHeaderOffset` to validate the current image and locate the next image in a package.
4. For extended images, read `MPI2_EXT_IMAGE_HEADER`, switch on `ImageType`, and then decode the following payload as flash layout data, supported devices, initialization footer, encrypted hashes, or product-specific data.
5. For variable-length records, use runtime counts such as `NumberOfLayouts`, `RegionsPerLayout`, `NumberOfDevices`, and `NumHash` before walking flexible arrays.

## Dependencies
- Uses MPI scalar types `U8`, `U16`, `U32`, and version type `MPI2_VERSION_UNION`.
- Some fields intentionally reuse protocol and capability constants defined elsewhere, such as `MPI2_IOCFACTS_PROTOCOL_*` and `MPI2_IOCFACTS_CAPABILITY_*`.
- Consumers must respect the on-image byte offsets rather than relying on compiler-specific padding assumptions in isolation.
- Firmware flashing and validation code must provide checksum/CRC and bounds checking; this header only defines metadata.

## Integration Points
- Firmware download and package-inspection paths use the signature, image size, next-offset, and component type constants.
- Flash layout tools consume `MPI2_FLASH_LAYOUT_DATA` to map image regions to controller flash partitions.
- Compatibility checks use `MPI2_SUPPORTED_DEVICES_DATA` against PCI vendor/device/revision information.
- Secure or authenticated image flows consume encrypted hash entries and algorithm constants.
- Initialization-image handling uses the init footer signatures and reset vector.
- Coredump-aware tooling can identify the coredump component signature and flash region type.

## Risks
- Variable-length arrays are present in flash layouts, supported-device lists, and encrypted hash data. Parsers must validate counts and total image bounds before indexing.
- Image chaining uses offsets supplied by the image itself. Invalid or malicious `NextImageHeaderOffset`, `ImageSize`, string offsets, or flash sizes can cause out-of-bounds reads unless checked.
- Signature constants are endian-sensitive values written as little-endian word patterns; byte-wise parsers need to compare consistently.
- MPI 2.6 component headers introduce fields and signatures that should not be blindly applied to classic MPI 2.0 images.
- Hash and encryption constants describe metadata only; using them as proof of authenticity without verifying the hash/encryption payload would be unsafe.

## Test/Build Signals
- Header-level signal: code that includes this file with the expected MPI base type definitions should compile and see `MPI2_FW_HEADER_SIZE`, `MPI26_IMAGE_HEADER_SIZE`, and `MPI2_EXT_IMAGE_HEADER_SIZE` as fixed layout sizes.
- Parser signal: known-good firmware packages should pass signature validation, maintain sane `ImageSize` and `NextImageHeaderOffset` chains, and decode extended image type values without falling into product-specific handling unexpectedly.
- Bounds signal: tests should include truncated images, zero counts, oversized counts, and bad next offsets to confirm consumers reject invalid metadata before walking flexible arrays.

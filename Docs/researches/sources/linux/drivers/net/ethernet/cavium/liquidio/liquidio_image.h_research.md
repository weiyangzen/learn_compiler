# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/liquidio_image.h

## Purpose
`liquidio_image.h` defines the on-disk/in-memory LiquidIO firmware image container consumed by the host driver when downloading firmware to Octeon. It names firmware filename components, limits metadata sizes, and declares the big-endian header and image descriptor layout checked by `octeon_download_firmware()`.

## Important APIs/Data Structures
- Filename/type constants: `LIO_FW_DIR`, `LIO_FW_BASE_NAME`, `LIO_FW_NAME_SUFFIX`, `LIO_FW_NAME_TYPE_NIC`, `LIO_FW_NAME_TYPE_AUTO`, and `LIO_FW_NAME_TYPE_NONE`.
- Size limits: `LIO_MAX_FW_TYPE_LEN`, `LIO_MAX_FW_FILENAME_LEN`, `LIO_MAX_FIRMWARE_VERSION_LEN`, `LIO_MAX_BOOTCMD_LEN`, and `LIO_MAX_IMAGES`.
- `LIO_NIC_MAGIC` identifies a valid LiquidIO NIC firmware bundle.
- `struct octeon_firmware_desc` holds a target load address, image length, and per-image CRC.
- `struct octeon_firmware_file_header` holds magic, version string, boot command, image count, up to 16 descriptors, padding, and header CRC.

## Control Flow
The header has no executable code. `octeon_download_firmware()` casts firmware bytes to `struct octeon_firmware_file_header`, validates `magic`, header CRC, version prefix, and `num_images`, then iterates over `desc[]` to write each image to Octeon memory before sending `bootcmd`.

## Dependencies
- Uses Linux fixed endian types such as `__be32` and `__be64`.
- Included by `octeon_console.c` for firmware parsing and download.

## Integration Points
- Firmware packaging tools must emit this exact header format in network byte order.
- The driver expects the image payloads to follow immediately after the full fixed-size header, in descriptor order.
- Version compatibility is checked against `LIQUIDIO_BASE_VERSION` in the console/firmware download implementation.

## Risks
- The header checksum covers the fixed header except its CRC field; any format extension must preserve checksum semantics.
- `num_images` above `LIO_MAX_IMAGES` is rejected, and payload sizing is trusted from descriptors during download.
- `bootcmd` is modified in place by appending host UTC time before command submission, so callers must provide writable firmware data.

## Test/Build Signals
- Build signal is inclusion by `octeon_console.c`.
- Runtime validation should cover bad magic, bad header CRC, incompatible version, excessive image count, multiple image descriptors, and boot command length near `LIO_MAX_BOOTCMD_LEN`.

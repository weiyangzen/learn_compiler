# Research: sources/linux/include/uapi/linux/bcm933xx_hcs.h

## Purpose
`bcm933xx_hcs.h` exposes the on-disk/on-image header format for Broadcom Cable Modem firmware files. It provides one fixed structure, `struct bcm_hcs`, that describes firmware metadata, load information, checksums, and filename storage.

## Important APIs/data structures
- `struct bcm_hcs`:
  - `magic` identifies the firmware header.
  - `control` stores format or boot-control flags.
  - `rev_maj` and `rev_min` encode firmware revision.
  - `build_date` carries the image build date value.
  - `filelen` stores the firmware file length.
  - `ldaddress` stores the intended load address.
  - `filename[64]` stores the embedded firmware filename.
  - `hcs` stores a header checksum.
  - `her_znaet_chto` is an exposed 16-bit field with an unclear semantic name.
  - `crc` stores a firmware checksum.

## Control flow
The header has no executable flow. The expected consumer flow is:
- Read the firmware image header into `struct bcm_hcs`.
- Check `magic` and possibly `control`/revision fields.
- Use `filelen`, `ldaddress`, and `filename` to identify and prepare the payload.
- Validate `hcs` and `crc` before accepting or loading the firmware image.

## Dependencies
- Includes `linux/types.h` for fixed-width UAPI integer types.
- Does not annotate endianness. Consumers must follow the firmware format's expected byte order from the implementation or image specification.

## Integration points
- Integrates with firmware parsers/loaders that support Broadcom BCM933xx cable-modem images.
- The structure is UAPI-visible, so external image tooling can use the same layout as the kernel.
- The fixed filename array provides a metadata bridge between firmware image generators and loaders.

## Risks
- No packing directive is present. ABI stability depends on the natural layout of the listed fixed-width fields and the 64-byte array.
- Endianness is not encoded in the field types, so cross-endian parsing must be handled deliberately by consumers.
- `filename` may not be NUL-terminated if the firmware fills all 64 bytes.
- The meaning of `her_znaet_chto` is unclear from the header; consumers should preserve it rather than reinterpret it casually.
- Validation based only on `magic` would be weak; both header and payload checksums should be considered by actual loaders.

## Test/build signals
- Header compile tests should verify inclusion with only `linux/types.h`.
- ABI tests should check `sizeof(struct bcm_hcs)` and field offsets because firmware images depend on exact layout.
- Parser tests should include valid and invalid checksum cases, full-length filenames, and cross-endian image samples if supported.
- Firmware-loading tests should reject images whose `filelen` or checksum fields are inconsistent with the actual payload.

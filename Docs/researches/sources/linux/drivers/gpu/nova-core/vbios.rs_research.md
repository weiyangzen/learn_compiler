# Research: sources/linux/drivers/gpu/nova-core/vbios.rs

## Purpose

This file extracts and parses NVIDIA VBIOS images from BAR0 ROM space to locate FWSEC Falcon firmware. It walks PCI ROM images, identifies PC-AT and FWSEC images, follows BIT/PMU lookup structures, and exposes FWSEC descriptor, ucode, and signature slices.

## Important APIs/Data Structures

- `VbiosIterator` reads ROM bytes from BAR0 and yields parsed `BiosImage` values.
- `Vbios` owns the selected `FwSecBiosImage` and exposes `fwsec_image()`.
- `BiosImageType` classifies PC-AT, EFI, NBSI, and FWSEC image types.
- `PciRomHeader`, `PcirStruct`, and `NpdeStruct` parse PCI ROM image headers and sizes.
- `BitHeader` and `BitToken` locate the BIT Falcon-data token in the PC-AT image.
- `PmuLookupTable` and `PmuLookupTableEntry` locate the production FWSEC ucode entry.
- `FwSecBiosBuilder` computes offsets into the second FWSEC image.
- `FwSecBiosImage::header()`, `ucode()`, and `sigs()` expose firmware descriptor, code/data, and RSA signatures.

## Control Flow

- `Vbios::new()` iterates all ROM images until the last image marker or scan limit.
- The first PC-AT image is converted to `PciAtBiosImage`; the first two FWSEC images are saved as builders; other image types are ignored.
- The second FWSEC builder uses the PC-AT BIT Falcon-data pointer and first FWSEC size to find the PMU lookup table.
- The PMU table is searched for the production FWSEC application ID, producing the Falcon ucode offset in the second FWSEC image.
- `FwSecBiosImage::header()` reads the descriptor version and decodes either v2 or v3 Falcon ucode descriptors.
- `ucode()` and `sigs()` compute slices after validating bounds.

## Dependencies

- `Bar0` MMIO reads access the VBIOS ROM aperture at `ROM_OFFSET`.
- Kernel `KVec`, device logging, alignment helpers, and `ARef` store copied image data and logs.
- Firmware descriptor/signature types come from `crate::firmware`.
- `FromBytes` is used for C-like header parsing.
- `FromSafeCast` handles offset and size conversions.

## Integration Points

- Nova firmware boot code can use `Vbios::fwsec_image()` to retrieve FWSEC firmware metadata and payloads.
- Falcon boot or FWSEC loading code consumes `FalconUCodeDesc`, ucode bytes, and `Bcrt30Rsa3kSignature` slices.
- BAR0 register access is used only during construction; after `Vbios` is built, data is copied into owned vectors.

## Risks

- ROM reading requires lengths to be multiples of 4 and uses native-endian `to_ne_bytes()` from BAR0 reads; firmware layout assumptions must match platform behavior.
- Offset arithmetic compensates for observed PC-AT, EFI, first FWSEC, second FWSEC ordering; unusual VBIOS layouts can fail.
- `read_more_at_offset()` only checks `offset > BIOS_MAX_SCAN_LEN`, so `offset + len` relies on later bounds and scan behavior.
- `sigs()` casts a byte pointer to `Bcrt30Rsa3kSignature`; alignment and layout must match the firmware descriptor.
- Missing any required PC-AT or two FWSEC images returns `EINVAL`, so unsupported boards fail early.

## Test/Build Signals

- Rust compilation catches descriptor and signature type drift.
- Parser tests with captured ROM images should validate multi-image traversal, NPDE sizing, BIT token lookup, PMU table offsets, and descriptor versions.
- Runtime boot logs around "Found BIOS image" and FWSEC descriptor debug output are useful diagnostics.
- Successful FWSEC/Falcon boot is the key integration signal.

# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_image.h

## Purpose
This header defines MPI 3.0 firmware/component image metadata formats. It describes component image headers, component and secure-boot manifests, extended image headers, supported-device lists, encrypted hash/public-key records, and auxiliary-processor image data used when validating or parsing controller firmware packages.

## Important APIs/data structures
`struct mpi3_component_image_header` is the primary component header. It records signatures, load and flash offsets, data and image sizes, string offsets, CRC, flags, secondary flash offset, ETP metadata, RMC/ETP interface versions, component image version, hash exclusion ranges, next-header offset, security version, and reserved space. Signature constants identify MPI3 image headers and component types such as application, first mutable, BSP, BIOS, HII, CPLD, manifest, OEM, RMC, SMM, and PSW.

`struct mpi3_comp_image_version` stores build/customer and generation/phase version fields. `struct mpi3_hash_exclusion_format` describes regions excluded from image hashing. `struct mpi3_ci_manifest_mpi` and `struct mpi3_sb_manifest_mpi` describe classic and secure-boot component manifests, while `union mpi3_ci_manifest` lets code view either form. Manifest element structures model component-image references, embedded keys, diagnostic keys, and component digests.

`struct mpi3_extended_image_header` describes chained extended image sections, with constants for NVDATA, supported devices, encrypted hash, RDE, auxiliary processor, and product-specific image types. Later structures describe supported PCI devices, encrypted hash entries and algorithms, and auxiliary-processor boot data.

## Control flow
There is no executable control flow. Firmware image parsing is expected to walk from one `mpi3_component_image_header` to another through `next_image_header_offset`, verify signatures and header size, inspect flags for flash/compressed/activation/signing requirements, and interpret string and data offsets relative to the image. Extended images are similarly walked through `next_image_header_offset` in `mpi3_extended_image_header`.

Manifest parsing first distinguishes classic MPI and secure-boot manifest types through `MPI3_CI_MANIFEST_TYPE_*`. Secure-boot manifests then use flexible manifest elements to locate component references, embedded public keys, and diagnostic authorization material. Hash-related structures describe the algorithms and key/signature payload sizes needed by validation code.

## Dependencies
The header depends on Linux endian typedefs and `u8`, plus common MPI definitions such as `union mpi3_version_union`. It assumes including code performs bounds checking, endian conversion, CRC or signature verification, and DMA/file buffer management. Several maximum-count macros default to one unless overridden before inclusion, allowing consumers to size structures for flexible arrays.

## Integration points
MPI3MR firmware update, image validation, and controller-package compatibility code can use this header to inspect images before download or activation. Supported-device records connect image metadata to PCI vendor/device/revision matching. Security manifest and encrypted-hash structures integrate with secure boot, diagnostic authorization, and public-key handling. Auxiliary-processor data integrates with controller components that require separate boot methods or load addresses.

## Risks
All offsets and sizes are untrusted image metadata until validated against the containing buffer. Incorrect bounds checks around string offsets, next-header offsets, flexible arrays, public-key sizes, signature sizes, or hash exclusions could cause out-of-bounds reads. Signature and algorithm constants are security-sensitive; accepting unknown or mismatched algorithms could weaken firmware validation. The macro name `MPI3_IMAGE_HASH_EXCUSION_NUM` appears misspelled but is the actual identifier used by the structure and should not be "corrected" casually.

Endian fields must be converted before arithmetic, and chained headers need loop/overflow protection. Count defaults of one are layout conveniences, not proof that only one record exists in real firmware data.

## Test/build signals
Build signals are successful inclusion with the common MPI version union and endian types available. Parser tests should cover valid and invalid header signatures, chained component and extended image offsets, signed/compressed/activation flag combinations, supported-device matching, manifest type selection, flexible manifest element traversal, hash exclusion bounds, encrypted hash algorithm decoding, and auxiliary processor records. Runtime validation signals include rejecting malformed images and accepting firmware packages whose metadata matches the controller.

# Research: sources/linux/drivers/gpu/drm/xe/xe_uc_fw_abi.h

## Purpose
`xe_uc_fw_abi.h` documents and defines the binary header layouts used by GuC, HuC, GSC, and late-binding firmware images. It provides packed structures and bit definitions used by firmware parsing code.

## Important APIs/Data Structures
CSS layout structures include `struct uc_css_rsa_info`, `struct uc_css_guc_info`, and `struct uc_css_header`, with bit masks for date/time, software version, submission version, private data, and ukernel info. GSC layout structures include `struct gsc_version`, `gsc_partition`, `gsc_layout_pointers`, `gsc_bpdt_header`, `gsc_bpdt_entry`, `gsc_cpd_header_v2`, `gsc_cpd_entry`, and `gsc_manifest_header`. Late-binding layout structures include `struct csc_fpt_header` and `struct csc_fpt_entry`.

## Control Flow
The header contains no executable control flow. Its documentation describes how parsers should walk firmware blobs: CSS header to uCode/RSA, HuC CPD entries to manifest and firmware section, GSC layout pointers to boot partition to BPDT to CPD to manifest, and late-binding FPT to CPD to manifest.

## Dependencies
It includes Linux build-bug and type headers. The packed structures and `static_assert(sizeof(struct uc_css_header) == 128)` are ABI constraints consumed by `xe_uc_fw.c`.

## Integration Points
`xe_uc_fw.c` uses these definitions to validate firmware sizes, extract release/compatibility versions, find CPD entries by name, discover GSC security version, compute RSA/uCode sizes, and locate CSS offsets in GSC-based HuC images.

## Risks
Any mismatch between these packed structures and firmware producer layouts can cause false rejection or incorrect parsing. Masks must match firmware bit allocation. The ABI comments are effectively parser requirements; changing structures requires coordinated firmware compatibility review.

## Test/Build Signals
Compile-time structure packing is checked for CSS header size. Runtime signals include successful parsing of CSS GuC/HuC blobs, GSC-layout blobs, and CPD manifest versions without size or signature errors.

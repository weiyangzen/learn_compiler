# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/tag.c

## Purpose
This file implements the shared CSS host tag helpers. It creates a `sh_css_tag_descr` from capture count, skip count, offset, and exp-id inputs, then packs the descriptor into the compact integer format consumed by CSS tag/event logic.

## Important APIs/Data Structures
The implemented APIs are `sh_css_create_tag_descr`, `sh_css_encode_tag_descr`. The important data structure is `struct sh_css_tag_descr` from the shared tag contract. The implementation also relies on tag bit-position macros such as `TAG_NUM_CAPTURES_SHIFT`, `TAG_OFFSET_SHIFT`, `TAG_SKIP_SHIFT`, and `TAG_EXP_ID_SHIFT` pulled in through the listed headers.

## Control Flow
`sh_css_create_tag_descr()` normalizes signed capture and offset values into magnitude-plus-sign fields, handles negative inputs by setting `TAG_CAP` or `TAG_EXP`, and stores skip and exp-id directly. `sh_css_encode_tag_descr()` asserts that each field fits its allotted bit width and then ORs shifted fields into a single encoded tag word.

## Dependencies
The direct dependencies are `tag.h`, `platform_support.h`, `assert_support.h`, `tag_local.h`. `assert_support.h` provides fit checks during encoding, `platform_support.h` supplies common CSS support, and `tag_local.h` connects the implementation to the shared descriptor layout.

## Integration Points
The public declaration is exposed through the tag public/wrapper headers. CSS capture scheduling and event code can use the encoded word as firmware-facing metadata while keeping host-side code readable through the descriptor structure.

## Risks
This is a bit-packing ABI. Any mismatch between the descriptor fields, sign flags, or shift constants changes the meaning of encoded tags. The assertions protect field width assumptions, but callers still need to provide semantically valid capture, skip, offset, and exp-id values.

## Test/Build Signals
Build coverage requires the tag headers and assert support to compile together. Focused tests should encode positive and negative capture counts, positive and negative offsets, boundary values for each shifted field, and round-trip expectations against firmware tag decoding.

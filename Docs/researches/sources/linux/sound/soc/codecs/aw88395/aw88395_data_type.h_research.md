# Research: sources/linux/sound/soc/codecs/aw88395/aw88395_data_type.h

## Purpose

`aw88395_data_type.h` defines the on-disk ACF firmware/profile schema and the in-memory profile descriptors shared by AW88395-family drivers. It is the contract between binary firmware containers, profile parsing, and runtime profile selection.

## Important APIs/data structures

- Header constants define fixed string sizes, `ACF_FILE_ID`, and maximum profile string length.
- `enum aw_cfg_hdr_version` distinguishes original and V1 ACF header layouts.
- `enum aw_cfg_dde_type` identifies direct device records, socket records, and default device records.
- `enum aw_sec_type` classifies sections such as raw registers, DSP config, DSP firmware, header-wrapped register sections, multiple-bin sections, project/monitor data, and limits.
- `enum profile_data_type` maps runtime profile slots to register, DSP config, and DSP firmware data.
- `enum aw_prof_type` enumerates built-in scene/profile IDs such as Music, Voice, Bypass, Notification, and Receiver.
- `struct aw_cfg_hdr`, `struct aw_cfg_dde`, and `struct aw_cfg_dde_v1` describe ACF headers and data descriptor entries.
- `struct aw_sec_data_desc`, `struct aw_prof_desc`, `struct aw_all_prof_info`, and `struct aw_prof_info` hold parsed profile data and names.

## Control flow

Firmware loading casts the raw ACF buffer to `struct aw_cfg_hdr`, validates ID/version/descriptor layout, then iterates descriptor entries. Matching entries are parsed into `aw_prof_desc` objects, each with up to three section descriptors. Later runtime update code selects `prof_info.prof_desc[prof_index]` and applies its register, DSP config, and DSP firmware sections.

## Dependencies

The file depends only on fixed-width Linux integer types and the AW88395-family parser/device code that interprets these structures. It is format-coupled to vendor-generated `*_acf.bin` files.

## Integration points

`aw88395_lib.c` uses every structure in this header to validate ACF containers and build profile lists. `aw88395_device.c` and `aw88399.c` use `aw_prof_desc` and `aw_sec_data_desc` when applying a selected profile. ALSA profile controls surface `prof_name_list` and `prof_desc[].id` to userspace.

## Risks

These structures are cast directly over firmware bytes, so packing, endianness, alignment, and bounds validation matter. The parser assumes descriptor fields such as `data_offset`, `data_size`, `data_crc`, `dev_profile`, and `chip_id` are trustworthy only after validation. V1 descriptors add string profile names and chip ID matching, so old and new paths must stay compatible.

## Test/build signals

Build signals include all AW88395-family parser/device files agreeing on enum values and structure fields. Runtime signals include rejecting bad `ACF_FILE_ID`, unsupported header versions, descriptor overflows, CRC mismatches, profile IDs beyond `AW88395_PROFILE_MAX`, and accepting valid original and V1 ACF files with the expected profile names and section data.

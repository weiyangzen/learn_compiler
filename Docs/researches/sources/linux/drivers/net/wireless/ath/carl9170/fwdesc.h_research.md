# Research: sources/linux/drivers/net/wireless/ath/carl9170/fwdesc.h

## Purpose

`fwdesc.h` defines the firmware descriptor block format used by `fw.c` and firmware builders. Descriptors advertise firmware features, memory layout, API/version metadata, checksums, sequence-table address, wake-on-WLAN capabilities, and the terminating descriptor marker.

## Important APIs and data structures

- `enum carl9170fw_feature_list` enumerates feature bits such as USB stream support, PHY/CAM commands, CAB queueing, BAR handling, PSM, RX filter, WOL, hardware counters, BA filtering, and byte-write command support.
- Descriptor magic constants include `OTUS_MAGIC`, `MOTD_MAGIC`, `CHK_MAGIC`, `TXSQ_MAGIC`, `WOL_MAGIC`, and `LAST_MAGIC`.
- `struct carl9170fw_desc_head` is the common packed descriptor header.
- `struct carl9170fw_otus_desc` is the main firmware capability and memory-layout descriptor.
- `struct carl9170fw_motd_desc`, `struct carl9170fw_chk_desc`, `struct carl9170fw_txsq_desc`, and `struct carl9170fw_wol_desc` define optional metadata and capability descriptors.
- Helpers `carl9170fw_fill_desc()`, `carl9170fw_for_each_hdr`, `carl9170fw_supports()`, `carl9170fw_desc_cmp()`, and `carl9170fw_size_check()` support descriptor construction and parsing.

## Control flow

Parsing flow is macro/helper driven. `fw.c` starts at the `OTUS_MAGIC` descriptor, iterates descriptor headers with `carl9170fw_for_each_hdr`, compares candidates with `carl9170fw_desc_cmp()`, and stops at `LAST_MAGIC`. Size checks limit firmware images to `CARL9170FW_MIN_SIZE` through `CARL9170FW_MAX_SIZE`, while descriptor-chain checks limit total descriptor parsing to `CARL9170FW_DESC_MAX_LENGTH`.

## Dependencies

- Uses endian helpers and packed layout compatible with firmware-generated binary descriptors.
- Feature bits map directly to commands from `fwcmd.h` and hardware capabilities used by `main.c`, `mac.c`, and `phy.c`.
- Date packing macros assume the driver/firmware convention of storing year offset from 2010.

## Integration points

- `fw.c` is the primary consumer and treats this file as the authoritative descriptor ABI.
- Firmware build tooling must emit descriptors matching these structures and version constants.
- `main.c` consumes feature-derived state initialized from `struct carl9170fw_otus_desc`.
- WOL and TX sequence-table support depend on optional `WOL_MAGIC` and `TXSQ_MAGIC` descriptors.

## Risks

- The feature enum explicitly warns not to reorder flags. Reordering changes every firmware feature bit.
- `CARL9170FW_LAST_DESC_SIZE` is defined as `sizeof(struct carl9170fw_fix_desc)`, not `sizeof(struct carl9170fw_last_desc)`. Existing parser behavior accepts descriptors by minimum length, so changing this may affect compatibility.
- Version compatibility depends on `min_ver` and `cur_ver` semantics in `CHECK_HDR_VERSION`; new descriptors need careful min/current values.
- Descriptor length corruption can cause parser rejection; all descriptor producers must preserve packed lengths exactly.

## Test and build signals

- Firmware parsing tests should cover valid descriptor chains, missing `LAST`, too-short descriptors, oversized descriptors, incompatible versions, unknown feature bits, and optional checksum presence/absence.
- Successful runtime parsing should report firmware release data and set feature-gated capabilities exactly as encoded by `feature_set`.
- Build signals include consumers compiling cleanly after any descriptor field or feature additions.

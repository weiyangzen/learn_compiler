# Research: sources/linux/drivers/net/wireless/ath/carl9170/fw.c

## Purpose

`fw.c` parses and validates the CARL9170 firmware image after it has been loaded. It locates the descriptor block, verifies descriptor structure and optional CRCs, checks mandatory firmware capabilities, initializes firmware-derived driver limits, and exposes supported interface modes and wiphy flags.

## Important APIs and data structures

- `carl9170_parse_firmware(struct ar9170 *ar)` is the external entry point.
- `carl9170_find_fw_desc()` scans firmware bytes for `OTUS_MAGIC`.
- `carl9170_fw_verify_descs()` validates descriptor lengths, bounds, and the terminating `LAST_MAGIC` descriptor.
- `carl9170_fw_find_desc()` searches parsed descriptors by magic, minimum length, and compatible revision.
- `carl9170_fw_checksum()` validates `CHK_MAGIC` CRC data when present.
- `carl9170_fw()` consumes the `struct carl9170fw_otus_desc` feature set and initializes `ar->fw` fields such as API version, memory block count, command buffers, streaming flags, RX size, beacon memory, VIF count, and firmware address.

## Control flow

`carl9170_parse_firmware()` first finds the descriptor header in `ar->fw.fw->data`, verifies the full descriptor chain, stores `ar->fw.desc`, prints driver/firmware version information, and calls `carl9170_fw()`. `carl9170_fw()` validates checksums and mandatory features, rejects unsupported API versions and suspicious sizing/address values, then enables optional features such as USB streams, RX filter, hardware counters, WOL, BA filtering, and power-save support. If beacon memory is valid, it expands supported interface modes to include IBSS and, when firmware supports CAB queueing, AP and mesh.

## Dependencies

- Internal headers: `carl9170.h`, `fwcmd.h`, `fwdesc.h` via `fwcmd.h`, and `version.h`.
- Kernel services: firmware loader types, CRC32, device logging, `device_set_wakeup_enable()`, and cfg80211/mac80211 wiphy configuration fields.
- Address validation depends on SRAM/PRAM constants from `hw.h`.

## Integration points

- USB probe/setup code must load `ar->fw.fw` before calling `carl9170_parse_firmware()`.
- `main.c` later relies on `ar->fw.vif_num`, `cmd_bufs`, `mem_blocks`, `mem_block_size`, `rx_size`, offload flags, interface modes, and optional feature booleans.
- `debug.c` reports firmware error counters and uses feature-derived sizes such as `ar->fw.mem_blocks`.
- `mac.c`, `phy.c`, and command paths depend on mandatory command support checked here.

## Risks

- Firmware descriptors are untrusted input. The code performs bounds and length checks, but all future descriptor additions must preserve those invariants.
- The checksum descriptor is optional; firmware without `CHK_MAGIC` is allowed with a warning, reducing tamper detection.
- Feature gating is central. Incorrectly accepting firmware without `CARL9170FW_COMMAND_PHY`, USB firmware init, or BAR handling would break core runtime paths.
- Interface-mode exposure depends on beacon address and length validation. A bad descriptor could otherwise advertise modes that cannot be supported safely.

## Test and build signals

- Bad firmware should fail with clear errors: unsupported firmware, damaged descriptors, checksum failure, unsupported API, missing mandatory features, or malicious sizing/address signs.
- Successful parsing logs driver and firmware API/version information and populates `wiphy->fw_version` when a MOTD descriptor is present.
- Runtime signals include correct interface modes, stream headroom changes when USB streaming is supported, and optional RX filter/hardware counter behavior matching firmware feature bits.

# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/img.c

## Purpose
`img.c` implements lookup helpers over parsed firmware metadata. It maps command IDs to firmware command versions, notification versions, BIOS table revision limits, and human-readable assert descriptions.

## Important APIs/data structures
- `iwl_fw_lookup_cmd_bios_supported_revision()` searches `fw->ucode_capa.cmd_bios_tables`.
- `iwl_fw_lookup_cmd_ver()` searches `fw->ucode_capa.cmd_versions` for command versions.
- `iwl_fw_lookup_notif_ver()` searches the same array for notification versions.
- `iwl_fw_lookup_assert_desc()` maps known firmware assert/error IDs to strings using `advanced_lookup[]`.

## Control flow
Command lookup normalizes pre-wide command IDs by treating missing group IDs as `LONG_GROUP`, then scans parsed metadata arrays. Missing arrays, missing entries, unsupported BIOS sources, or `IWL_FW_CMD_VER_UNKNOWN` return the supplied default. Assert lookup masks off `FW_SYSASSERT_CPU_MASK` and returns the matching string or the default final `ADVANCED_SYSASSERT` entry.

## Dependencies
- Firmware metadata structures from `img.h` and `file.h`.
- Command ID helpers such as `iwl_cmd_groupid()` and `iwl_cmd_opcode()`.
- BIOS source enum values from firmware command headers.

## Integration points
- `debugfs.c` prints command/notification versions and capabilities.
- `dhc-utils.h`, `init.c`, and many command senders use version lookup to select ABI variants.
- `dump.c` uses assert description lookup for log output.

## Risks
- Linear scans are simple but depend on parser-populated counts being correct.
- Returning the caller-supplied default can hide missing firmware metadata if call sites choose permissive defaults.
- Command group normalization is compatibility-sensitive for old commands that predate wide groups.

## Test/build signals
- Tests should cover missing metadata, unknown-version entries, ACPI vs UEFI BIOS revision selection, grouped and ungrouped command IDs, and masked assert IDs.
- Runtime signal is correct command version gating, especially for marker commands and SoC latency logic.

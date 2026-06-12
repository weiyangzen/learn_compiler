# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/dmi.c

## Purpose
Provides x86/ACPI-era board quirks for systems with generic or missing firmware naming data. It selects board-specific NVRAM/firmware board types based on DMI strings and chip id/revision.

## Important APIs/data structures
`struct brcmf_dmi_data` binds chip id, chip revision, and board-type string. Static entries describe known tablets, mini PCs, and handhelds. `dmi_platform_data` lists DMI match rules and associates each match with `brcmf_dmi_data`. `brcmf_dmi_probe` updates `settings->board_type`.

## Control flow
During module parameter assembly, `brcmf_get_module_param` calls `brcmf_dmi_probe` when no platform data matched. The probe first walks explicit quirk entries and applies the board type only when both DMI and chip/revision match. If no quirk matches, it can synthesize a board type from system vendor/product strings when available.

## Dependencies
Uses Linux DMI APIs, mod device table definitions, `core.h`, `common.h`, and Broadcom chip id constants.

## Integration points
The selected `board_type` is consumed by firmware request code to try board-specific filenames before generic firmware/NVRAM names.

## Risks
DMI strings are often generic, so entries require precise matching to avoid loading wrong NVRAM. Static `dmi_board_type` storage is shared and assumes immutable DMI data. New devices need sorted, chip-validated additions.

## Test/build signals
Only built when `CONFIG_DMI` enables the declaration in `common.h`. Runtime signals include board-specific firmware path attempts and successful firmware/NVRAM loading on listed devices.

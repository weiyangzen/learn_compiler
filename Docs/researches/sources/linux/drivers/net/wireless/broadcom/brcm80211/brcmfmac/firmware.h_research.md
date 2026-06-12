# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.h

## Purpose
Declares firmware filename mapping macros, request item structures, and async firmware request APIs for brcmfmac.

## Important APIs/data structures
`struct brcmf_firmware_mapping` maps chip/revision masks to firmware basenames. `BRCMF_FW_DEF`, `BRCMF_FW_CLM_DEF`, and `BRCMF_FW_ENTRY` define module firmware names and mapping entries. `enum brcmf_fw_type` distinguishes binary firmware and NVRAM. `struct brcmf_fw_item` stores path, type, flags, and loaded binary or NVRAM data. `struct brcmf_fw_request` contains PCI domain/bus numbers, item count, board-type alternatives, and flexible item array. `struct brcmf_fw_name` pairs extension with caller-provided path storage.

## Control flow
Bus modules declare mapping tables and name arrays, allocate a request with `brcmf_fw_alloc_request`, then call `brcmf_fw_get_firmwares` with a completion callback. Loaded data is returned in the same request object.

## Dependencies
Uses Linux firmware object type, module firmware declarations, counted flexible arrays, and global firmware path state from `common.c` through implementation.

## Integration points
Firmware request objects feed bus-specific firmware/NVRAM download code. Board types from DMI/OF/ACPI influence `board_types`.

## Risks
Path buffers are fixed at `BRCMF_FW_NAME_LEN`; callers must provide valid storage. Optional items suppress missing-file failures. Revision masks assume chip revisions fit in `u32` bit positions.

## Test/build signals
Kbuild should emit firmware metadata for declared basenames. Probe logs should show chosen firmware basename and successful asynchronous callback.

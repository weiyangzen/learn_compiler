# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.c

## Purpose
Builds firmware request paths, asynchronously loads firmware/NVRAM items, normalizes NVRAM contents, handles board-specific alternatives, and supports platform/EFI/bcm47xx NVRAM fallbacks.

## Important APIs/data structures
Public functions are `brcmf_fw_alloc_request`, `brcmf_fw_get_firmwares`, and `brcmf_fw_nvram_free`. Internal `struct nvram_parser` tracks state-machine parsing. `struct brcmf_fw` tracks asynchronous request context, current item, board-type index, and completion callback.

## Control flow
`brcmf_fw_alloc_request` maps chip/revision to a firmware basename, applies global alternative firmware path, and fills request items with extensions. `brcmf_fw_get_firmwares` validates input, allocates context, tries first board-specific path when available, and falls back to canonical path. Completion handlers process items sequentially: binaries retain firmware blobs; NVRAM data comes from file, bcm47xx NVRAM, or EFI variable, then is stripped. The NVRAM parser removes comments/invalid entries, handles multi-device v1/v2 prefixes using PCI domain/bus, strips MAC when platform MAC exists, adds default boardrev, appends platform MAC, pads to 4 bytes, and adds the Broadcom length token.

## Dependencies
Uses Linux firmware, EFI, device, module, slab APIs; bcm47xx NVRAM helper; `debug.h`, `firmware.h`, `core.h`, `common.h`, and `chip.h`.

## Integration points
Bus-specific firmware download code creates requests and receives loaded items through callbacks. DMI/common board type and global firmware path directly influence path selection.

## Risks
NVRAM parsing is format-sensitive and silently returns NULL for unmatched multi-device data. Async failure frees the request and passes NULL to callback. Board-type fallback order matters. EFI country-code rewriting is regulatory-sensitive. This snapshot includes duplicate comment text but core logic is visible.

## Test/build signals
Build with/without `CONFIG_EFI`; runtime firmware loading should show selected firmware basename, board-specific fallback attempts, NVRAM length, and successful callback before bus firmware download.

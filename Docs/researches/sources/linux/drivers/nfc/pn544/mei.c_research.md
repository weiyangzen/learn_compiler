# Research: sources/linux/drivers/nfc/pn544/mei.c

## Purpose
Implements the MEI physical transport binding for PN544 HCI NFC devices handled through Intel Management Engine Interface. It allocates the generic NFC MEI PHY and registers the PN544 HCI core with NOP LLC framing.

## Important APIs/data structures
Probe/remove are `pn544_mei_probe()` and `pn544_mei_remove()`. The file uses `struct nfc_mei_phy` from `mei_phy.h`, `mei_phy_ops`, and MEI device ID table entry `{ "pn544", MEI_NFC_UUID, MEI_CL_VERSION_ANY }`.

## Control flow
Probe allocates an NFC MEI PHY for the MEI client, then calls `pn544_hci_probe()` with `LLC_NOP_NAME`, MEI NFC header size, no tailroom, maximum MEI HCI payload, and no firmware download callback. On failure it frees the MEI PHY. Remove obtains PHY driver data, removes the PN544 HCI device, and frees the MEI PHY.

## Dependencies
Depends on Linux MEI client bus, NFC HCI/LLC, the shared `nfc_mei_phy` implementation, and the PN544 common core.

## Integration points
Registers as a `mei_cl_driver` named `pn544`. The common core handles all HCI/NFC operations while MEI PHY handles actual transport reads/writes.

## Risks
Firmware download is unsupported on this path because `fw_download` is passed as NULL. Correct MEI client data setup is delegated to `nfc_mei_phy_alloc()`. Any MEI transport framing changes must stay aligned with `MEI_NFC_HEADER_SIZE` and `MEI_NFC_MAX_HCI_PAYLOAD`.

## Test/build signals
Build requires `NFC_MEI_PHY` and PN544 core. Runtime signs include successful MEI client probe, HCI device registration, no firmware download support, and clean removal freeing both HCI and MEI PHY state.

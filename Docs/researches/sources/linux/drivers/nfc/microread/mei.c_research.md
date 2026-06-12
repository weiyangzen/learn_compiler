# Research: sources/linux/drivers/nfc/microread/mei.c

## Purpose
This file binds the shared Microread HCI NFC core to NFC devices exposed over the Intel MEI bus.

## Important APIs/Data Structures
The MEI client driver is `microread_driver`, with `microread_mei_probe` and `microread_mei_remove`. The match table `microread_mei_tbl` binds driver name `microread`, `MEI_NFC_UUID`, and any MEI client version. It uses `struct nfc_mei_phy` from `../mei_phy.h`.

## Control Flow
Probe allocates an MEI NFC PHY with `nfc_mei_phy_alloc`, calls `microread_probe` with `mei_phy_ops`, `LLC_NOP_NAME`, MEI header headroom, zero tailroom, and maximum MEI HCI payload, then stores the resulting HCI device in the PHY. If core probe fails, it frees the MEI PHY. Remove fetches the PHY from MEI client driver data, removes the Microread HCI device, and frees the MEI PHY.

## Dependencies
The file depends on the MEI client bus, NFC LLC names, `mei_phy.h`, and the exported Microread core APIs.

## Integration Points
`mei_phy.c` supplies transport operations and MEI frame handling. `microread.c` supplies NFC HCI logic. The MEI bus discovers compatible devices using `MEI_NFC_UUID`.

## Risks
This layer is thin, so most risk is lifetime ordering: the HCI device must be removed before disabling/freeing the MEI PHY, and probe failure must not leave MEI driver data pointing at a partially registered core. LLC is `LLC_NOP_NAME`, so framing is entirely the responsibility of the MEI PHY.

## Test/Build Signals
Build requires `CONFIG_NFC_MICROREAD_MEI` and `CONFIG_NFC_MEI_PHY`. Runtime signals include MEI client match on the NFC UUID, successful MEI PHY allocation, Microread HCI registration, and clean remove with no callbacks after `nfc_mei_phy_free`.

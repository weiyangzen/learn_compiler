# Research: sources/linux/drivers/nfc/mei_phy.h

## Purpose
This header defines the shared NFC-over-MEI PHY interface used by HCI NFC controller drivers.

## Important APIs/Data Structures
It defines `MEI_NFC_UUID`, `MEI_NFC_HEADER_SIZE`, `MEI_NFC_MAX_HCI_PAYLOAD`, and `struct nfc_mei_phy`. The structure stores the MEI client device, associated NFC HCI device, send wait queue, interface version/vendor/radio identifiers, request and received request IDs, powered state, and hard-fault state.

The exported API is `mei_phy_ops`, `nfc_mei_phy_alloc`, and `nfc_mei_phy_free`.

## Control Flow
The header has no runtime flow. A MEI transport driver matches `MEI_NFC_UUID`, allocates a PHY with `nfc_mei_phy_alloc`, passes `mei_phy_ops` to an HCI driver, and later calls `nfc_mei_phy_free`.

## Dependencies
The header depends on the MEI client bus, NFC HCI declarations, and UUID helpers.

## Integration Points
`mei_phy.c` implements the declarations. `microread/mei.c` consumes them to bind the Microread HCI core to Intel MEI NFC devices.

## Risks
The header size and payload constants are part of the MEI NFC wire contract. `struct nfc_mei_phy` is shared across transport and core code, so changes can affect callback lifetime, send completion, and HCI device ownership.

## Test/Build Signals
Compile `mei_phy.c` and MEI-backed HCI drivers with `CONFIG_NFC_MEI_PHY`. Runtime matching should use the UUID and any MEI client version accepted by the consuming driver.

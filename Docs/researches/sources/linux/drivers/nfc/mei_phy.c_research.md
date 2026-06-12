# Research: sources/linux/drivers/nfc/mei_phy.c

## Purpose
This file implements a reusable NFC HCI PHY over Intel MEI client devices. It wraps HCI frames in MEI NFC headers, performs MEI NFC maintenance commands for interface version and connection setup, serializes sends with request IDs, receives frames through an MEI RX callback, and exports `mei_phy_ops` plus allocation/free helpers for NFC HCI drivers such as Microread.

## Important APIs/Data Structures
Exported symbols are `mei_phy_ops`, `nfc_mei_phy_alloc`, and `nfc_mei_phy_free`. The public state object is `struct nfc_mei_phy` from `mei_phy.h`. Internal packed wire structures include `mei_nfc_hdr`, `mei_nfc_cmd`, `mei_nfc_reply`, `mei_nfc_if_version`, `mei_nfc_connect`, and `mei_nfc_connect_resp`.

The PHY ops are `nfc_mei_phy_write`, `nfc_mei_phy_enable`, and `nfc_mei_phy_disable`.

## Control Flow
Allocation creates and initializes `struct nfc_mei_phy`, stores the MEI client device, initializes the send wait queue, and attaches the PHY to the MEI device. Enable powers the MEI client with `mei_cldev_enable`, sends the interface-version command, sends the connect command using the discovered IVN/vendor ID, registers `nfc_mei_rx_cb`, and marks the PHY powered.

Transmit path `nfc_mei_phy_write` calls `mei_nfc_send`, which allocates a header-prefixed buffer, fills an HCI send command with the current request ID, sends it with `mei_cldev_send`, then waits up to one second for an ACK frame with the matching request ID. Receive callback allocates an skb, reads from MEI, treats `MEI_NFC_CMD_HCI_SEND` as a send acknowledgment, otherwise strips the MEI header and forwards the HCI payload through `nfc_hci_recv_frame`.

## Dependencies
The file depends on MEI client bus APIs, NFC HCI receive APIs, skb allocation, wait queues, packed wire structures, and logging/debug hex dump helpers.

## Integration Points
`microread/mei.c` allocates this PHY, passes `mei_phy_ops` into `microread_probe`, stores `phy->hdev`, and frees it on remove. The MEI client device ID and UUID are defined in `mei_phy.h`. The HCI driver above this layer sees a normal `nfc_phy_ops` transport.

## Risks
Send completion relies on matching `recv_req_id` to `req_id` and a one-second timeout; lost or reordered ACKs can stall or fail writes. `nfc_mei_phy_free` disables the MEI device unconditionally, so callers must not free while callbacks can still use `phy->hdev`. The RX callback drops frames smaller than the header and ignores `hard_fault`, but the file does not set `hard_fault` itself. Wire structures are packed and size constants must stay aligned with firmware expectations.

## Test/Build Signals
Build requires `CONFIG_NFC_MEI_PHY`, MEI client bus, and NFC HCI. Runtime signals include MEI client enable, interface-version parsing, connect response logging, RX callback registration, successful HCI frame transmission with ACK wakeups, inbound frames reaching `nfc_hci_recv_frame`, and clean disable/free during driver removal.

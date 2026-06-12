# Research: sources/linux/drivers/nfc/microread/microread.c

## Purpose
This file implements the Inside Secure Microread NFC HCI core. It maps proprietary Microread gates, pipes, commands, and events onto the Linux NFC HCI framework, supports reader and target modes, handles polling setup, target discovery, initiator/target data exchange, DEP link management, and exports probe/remove APIs for physical transports.

## Important APIs/Data Structures
The exported APIs are `microread_probe` and `microread_remove`. `struct microread_info` stores PHY ops, PHY identifier, HCI device, and one outstanding async callback context. `microread_gates` maps HCI gate IDs to preconfigured pipe IDs. `microread_hci_ops` provides the NFC HCI callbacks: open/close, ready, transmit, start poll, DEP link up/down, target resolution, initiator transceive, target send, and event handling.

## Control Flow
Probe allocates `microread_info`, copies the gate map into `nfc_hci_init_data`, sets the session ID and short-clear quirk, computes supported protocol masks, allocates an HCI device with transport headroom/tailroom plus Microread command overhead, registers it, and returns the HCI device to the transport.

Opening enables the PHY; HCI ready subscribes reader gates to required discovery events. Polling builds a protocol mask for ISO14443A/B, MIFARE, Jewel, Felica, and NFC-DEP, configures P2P general bytes and target mode when needed, stops previous discovery, then sends a Microread discovery-start event. Initiator transceive either sends P2P events or wraps reader commands with control bits and optional Type 1 CRC, stores the async callback, and uses `nfc_hci_send_cmd_async`. Events dispatch target discovery, P2P target activation/deactivation, reader/card data exchange, field events, and fallback standard handling.

## Dependencies
The file depends on NFC core/HCI APIs, NFC protocol masks, skb manipulation, CRC-CCITT, endian helpers, the transport-facing `microread.h`, and physical-layer `nfc_phy_ops` supplied by I2C or MEI modules.

## Integration Points
`microread/i2c.c` and `microread/mei.c` call `microread_probe` with different LLC names and framing capacities. The NFC subsystem calls into `microread_hci_ops`. Target discovery is reported with `nfc_targets_found`, DEP link state with `nfc_dep_link_is_up`, and target-mode traffic with `nfc_tm_*` helpers.

## Risks
Event payload parsing assumes gate-specific byte layouts; malformed or short skbs can cause incorrect target metadata unless every length is validated. Only some target discovery paths validate UID length, and several offsets are used directly. There is only one stored async callback context, so overlapping custom exchanges would overwrite state. Type 1 CRC insertion and RF error byte stripping must match controller firmware expectations. Many events return `1` to request standard HCI processing, so driver-specific and framework handling must remain aligned.

## Test/Build Signals
Build requires `CONFIG_NFC_MICROREAD` and CRC-CCITT. Runtime signals include HCI registration, PHY open/close calls, successful discovery subscriptions, polling for each supported protocol, target discovery events for A/B/Jewel/Felica, P2P initiator and target activation/data paths, async transceive callbacks with RF error translation, and clean unregister/free on transport removal.

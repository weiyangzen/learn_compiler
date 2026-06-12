# Research: sources/linux/drivers/bluetooth/btrsi.c

## Purpose
Provides a small Bluetooth shim for Redpine/RSI 91x devices. It adapts the RSI coexistence/protocol layer to Linux HCI by registering an HCI device, translating packet send/receive calls, and handling headroom/alignment requirements for the lower transport.

## Important APIs/data structures
- `struct rsi_hci_adapter` links the RSI private pointer, protocol-ops table, and HCI device.
- HCI callbacks are `rsi_hci_open()`, `rsi_hci_close()`, `rsi_hci_flush()`, and `rsi_hci_send_pkt()`.
- Receive and lifecycle hooks are `rsi_hci_recv_pkt()`, `rsi_hci_attach()`, and `rsi_hci_detach()`.
- Exported integration object: `const struct rsi_mod_ops rsi_bt_ops`.
- Alignment constants `RSI_DMA_ALIGN`, `RSI_FRAME_DESC_SIZE`, and `RSI_HEADROOM_FOR_BT_HAL` drive SKB preparation.

## Control flow
- `rsi_hci_attach()` is called by the RSI core, allocates the adapter, stores it in the RSI context via `set_bt_context`, allocates an HCI device, chooses `HCI_SDIO` or `HCI_USB` bus type based on the underlying host interface, installs the send/open/close/flush callbacks, and registers the HCI device.
- `rsi_hci_send_pkt()` updates HCI TX counters, ensures enough headroom for the RSI frame descriptor plus DMA alignment, reallocates and realigns the SKB when necessary, then hands the packet to `proto_ops->coex_send_pkt(..., RSI_BT_Q)`.
- `rsi_hci_recv_pkt()` decodes the packet length from the RSI frame descriptor, allocates a new SKB, copies the Bluetooth payload from behind the 16-byte descriptor, sets the packet type from byte 14, updates RX counters, and forwards the frame to `hci_recv_frame()`.
- `rsi_hci_detach()` unregisters and frees the HCI device and then frees the adapter object.

## Dependencies
- Bluetooth HCI core and SKB helpers.
- RSI protocol/core interfaces from `<net/rsi_91x.h>`, especially `struct rsi_proto_ops`, `coex_send_pkt`, `set_bt_context`, and `get_host_intf`.
- Standard kernel alignment helpers.

## Integration points
- Does not probe hardware directly; instead, it is attached by the RSI common stack through the exported `rsi_bt_ops`.
- Bridges Bluetooth traffic into the RSI coexistence queue `RSI_BT_Q`.
- Selects HCI bus type based on whether the underlying RSI host interface is SDIO or USB.

## Risks
- RX trusts the RSI descriptor length field enough to allocate and copy that many bytes; malformed descriptors can waste memory or produce truncated/oversized HCI frames.
- The TX realignment path manipulates SKB head/tail pointers manually after reallocation, so it is sensitive to subtle buffer arithmetic bugs.
- Open/close/flush are effectively no-ops, which is simple but leaves power/lifecycle semantics entirely to the surrounding RSI stack.

## Test/build signals
- Build signals include the exported `rsi_bt_ops` symbol and standalone module init/exit stubs.
- Runtime success signals include successful HCI registration during attach, correct bus-type selection, and successful lower-layer transmission through `coex_send_pkt`.
- Runtime failure signals include HCI allocation/registration failures, SKB reallocation failures on TX, and RX allocation failures.

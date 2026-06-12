# Research: sources/linux/drivers/net/wireless/intersil/p54/p54usb.h

## Purpose
This header defines the USB transport data contract for p54 devices. It collects NET2280 bridge register offsets, USB pipe addresses, firmware upload constants, hardware type ids, transport TX headers, register access packet formats, and the USB private state structure.

## Important APIs/Data Structures
Important constants include `NET2280_BASE`, `NET2280_BASE2`, NET2280 GPIO/devinit/IRQ/endpoint register offsets, `P54U_DEV_BASE`, `P54U_FW_BLOCK`, `X2_SIGNATURE`, and `P54U_PIPE_NUMBER`. `enum p54u_pipe_addr` names USB endpoint addresses for data, management, bridge, device, and interrupt pipes.

Key data structures are `struct net2280_tx_hdr`, `struct lm87_tx_hdr`, `struct net2280_reg_write`, `struct net2280_reg_read`, `struct x2_header`, `struct p54u_rx_info`, `enum p54u_hw_type`, and `struct p54u_priv`. `struct p54u_priv` embeds `struct p54_common` and adds USB device/interface pointers, firmware upload callback, hardware type, RX queue, submitted URB anchor, firmware pointer, and firmware completion.

## Control Flow
There is no standalone control flow. `p54usb.c` uses these definitions to choose endpoints, format register messages, upload firmware, prepare TX headers, track RX URB ownership through `skb->cb`, and maintain per-device USB state.

## Dependencies
The header includes `p54pci.h` for ISL38xx register definitions and `<linux/usb/net2280.h>` for NET2280 bit definitions. It assumes p54 common types, USB core types, firmware types, SKB queues, anchors, and completions are visible through users of the header.

## Integration Points
This is the private interface between p54 USB bus code and p54 common code. Fields inside `struct p54u_priv` are initialized in probe, used by firmware upload and URB callbacks, and passed through the embedded `p54_common` to mac80211 registration.

## Risks
Endpoint numbers and NET2280 register constants are hardware ABI values; changing them breaks device boot or data transfer. Packed header layouts must match firmware expectations. The `skb->cb` overlay for `struct p54u_rx_info` relies on the control buffer being large enough and not reused before the RX callback finishes.

## Test/Build Signals
Build validation comes from compiling `p54usb.c` for both hardware paths. Runtime validation is indirect: successful endpoint recognition, firmware upload, NET2280 register reads/writes, LM87 checksum TX, RX callback reuse, and suspend/resume all demonstrate that the header constants and structures match hardware behavior.

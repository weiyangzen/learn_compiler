# Research: sources/linux/drivers/net/usb/cdc_mbim.c

## Purpose
This file implements CDC MBIM mobile broadband data support on top of the CDC NCM transport helpers. It binds MBIM or NCM/MBIM dual-mode functions, registers a control-plane `cdc-wdm` subdriver, maps MBIM IPS/DSS sessions to VLAN IDs, converts raw IP datagrams to Ethernet-shaped skbs for `usbnet`, and handles MBIM-specific suspend/resume ordering.

## Important APIs/Data Structures
`struct cdc_mbim_state` overlays `dev->data` and stores the underlying `cdc_ncm_ctx`, the `cdc-wdm` subdriver, and driver flags. `enum cdc_mbim_flags` includes `FLAG_IPS0_VLAN`, which changes how IPS session 0 is represented. The driver reuses `cdc_ncm_bind_common()`, `cdc_ncm_fill_tx_frame()`, `cdc_ncm_rx_verify_nth16()`, and `cdc_ncm_rx_verify_ndp16()`.

`cdc_mbim_netdev_ops` extends NCM netdev operations with VLAN add/kill hooks. `cdc_mbim_tx_fixup()` maps Ethernet/VLAN packets into MBIM NDP signatures, while `cdc_mbim_rx_fixup()` maps MBIM NDP signatures back into Ethernet/VLAN skbs. `cdc_mbim_process_dgram()` creates Ethernet headers around IP or DSS payloads.

## Control Flow
`cdc_mbim_bind()` selects MBIM altsetting for dual-mode functions when preferred, rejects non-MBIM current altsettings, calls `cdc_ncm_bind_common()` with MBIM data altsetting and quirk flags, and then registers `usb_cdc_wdm_register()` using the MBIM descriptor's max control message size and the status endpoint. After successful WDM registration it clears `dev->status` so `usbnet` does not consume MBIM control notifications, marks the netdev `IFF_NOARP`, enables VLAN TX/filter features, and installs MBIM netdev ops.

TX removes Ethernet or VLAN Ethernet headers, validates IPv4/IPv6 versus DSS session expectations, maps VLAN IDs 0-255 to IPS sessions and 256-511 to DSS sessions, optionally remaps VLAN 4094 to IPS0, and fills an NCM frame with an MBIM NDP signature. RX verifies the NCM NTH/NDP headers, decodes IPS/DSS signatures and session IDs, emits each datagram as an skb, and can synthesize IPv6 Neighbor Advertisements for devices that require replies despite `IFF_NOARP`.

## Dependencies
This file depends on CDC NCM internals, `cdc-wdm`, WWAN port registration, VLAN acceleration, IPv4/IPv6 header parsing, optional IPv6 neighbor discovery, `usbnet`, and USB CDC MBIM descriptors.

## Integration Points
The USB device table matches generic MBIM and duplicate NCM/MBIM entries plus vendor quirks for Huawei, HP, Telit, and Ericsson. It registers `cdc_mbim_driver` with `usbnet_probe()`, custom suspend/resume, and generic disconnect. Control-plane integration is through `usb_cdc_wdm_register()` and the subdriver's suspend/resume/disconnect/manage_power callbacks.

## Risks
The session-to-VLAN mapping is narrow and intentionally drops unsupported VLAN ranges or wrong protocol/session combinations. `CDC_NCM_FLAG_NDP_TO_END` can restrict each NTB to one NDP, reducing multiplexing performance. Suspend and resume must keep `usbnet` and `cdc-wdm` states consistent. IPv6 neighbor solicitation handling is conditional and sensitive to VLAN device lookup under RCU. Incorrect altsetting selection can bind the NCM driver instead of MBIM or vice versa.

## Test/Build Signals
Build signals include resolving `cdc_ncm_*` exported helpers, `usb_cdc_wdm_register()`, VLAN helpers, and optional IPv6 neighbor APIs. Runtime signals include successful MBIM control port creation, no `usbnet` consumption of the interrupt endpoint after bind, IP session 0 and VLAN sessions passing traffic, DSS session handling, Huawei/Telit quirk devices probing, suspend/resume of both data and WDM control paths, and `prefer_mbim` interaction with dual NCM/MBIM functions.

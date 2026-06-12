# Research: sources/linux/drivers/net/usb/zaurus.c

## Purpose

`zaurus.c` is a usbnet minidriver for Sharp Zaurus PDAs and compatible products that present non-standard CDC Ethernet or pseudo-MDLM/BLAN USB networking interfaces. It adapts these devices to the generic `usbnet` framework by selecting device IDs, validating pseudo-MDLM descriptors, applying the Zaurus/Belcarra CRC framing rule on TX, and using usbnet common probe, disconnect, suspend, and resume logic.

The source documents why this driver exists: known devices claim standards conformance but violate CDC Ethernet or CDC MDLM expectations. The minidriver therefore avoids relying on all standard CDC behavior and supplies device-specific framing and binding choices.

## Important APIs and Data Structures

- `zaurus_tx_fixup()` is the core packet-framing callback. It appends a little-endian Ethernet FCS/CRC32 to outgoing packets, expanding the skb if necessary.
- `zaurus_bind()` increases `hard_header_len` by six bytes, adjusts `rx_urb_size`, and delegates CDC-style binding to `usbnet_generic_cdc_bind()`.
- `always_connected()` is a `check_connect` callback returning success for PDA-style devices that are treated as connected whenever present.
- `zaurus_sl5x00_info`, `zaurus_pxa_info`, and `olympus_mxl_info` are `struct driver_info` instances with `FLAG_POINTTOPOINT | FLAG_FRAMING_Z`, `zaurus_bind`, `usbnet_cdc_unbind`, and `zaurus_tx_fixup`.
- `safe_guid` and `blan_guid` identify pseudo-MDLM descriptor GUIDs accepted by this driver.
- `blan_mdlm_bind()` parses CDC MDLM and MDLM detail descriptors from interface extra data, validates BLAN/SAFE forms and framing capabilities, adjusts header/URB sizing, and then uses `usbnet_get_endpoints()`.
- `bogus_mdlm_info` is the `driver_info` used for pseudo-MDLM BLAN devices.
- `products[]` is the USB device ID table mapping Sharp, Motorola, Olympus, and Logitech devices or interface classes to the appropriate `driver_info`.
- `zaurus_driver` is the USB driver object and delegates lifecycle hooks to usbnet generic helpers.

## Control Flow

USB matching starts with `products[]`. Entries either match specific vendor/product IDs plus CDC Ethernet-like interface information or use `USB_DEVICE_AND_INTERFACE_INFO()` for pseudo-MDLM interfaces. The selected entry carries a `driver_info` pointer that `usbnet_probe()` consumes.

For CDC-Ethernet-like Zaurus devices, `usbnet_probe()` calls `zaurus_bind()`. That function reserves extra link-layer headroom for the device's CRC/padding framing by increasing `net->hard_header_len` and setting `dev->rx_urb_size` to header length plus MTU, then delegates to `usbnet_generic_cdc_bind()` for the common CDC setup and endpoint handling.

For pseudo-MDLM devices, `usbnet_probe()` calls `blan_mdlm_bind()`. It walks the current altsetting's class-specific extra descriptors, accepts exactly one MDLM descriptor with the BLAN or SAFE GUID, accepts exactly one MDLM detail descriptor with known SAFE or BLAN lengths, and verifies that data capabilities are compatible with Zaurus framing apart from the tolerated PADBEFORE bit. Once validated, it applies the same header/URB size adjustment and calls `usbnet_get_endpoints()` to find bulk endpoints.

Normal TX goes through the usbnet core into `zaurus_tx_fixup()`. The function ensures enough writable tailroom, copying and freeing the original skb if necessary, computes `crc32_le(~0, skb->data, skb->len)`, inverts the result, and appends four FCS bytes. The `padlen` variable reserves two extra bytes of expansion space, matching the framing notes even though this function appends the CRC itself.

Lifecycle control is otherwise inherited from `usbnet`: `zaurus_driver.probe` is `usbnet_probe`, disconnect is `usbnet_disconnect`, suspend is `usbnet_suspend`, resume is `usbnet_resume`, and `module_usb_driver()` registers the module.

## Dependencies

The file depends on Linux USB core matching and descriptor types, CDC descriptor definitions, netdevice and skb APIs, CRC32 support, and the usbnet framework declared by `<linux/usb/usbnet.h>`. It also depends on generic CDC usbnet helpers, specifically `usbnet_generic_cdc_bind()` and `usbnet_cdc_unbind()`, which are not defined in this source file but are used as integration hooks.

The driver inherits most queueing, RX/TX submission, PM, netdev ops, ethtool behavior, and disconnect handling from `usbnet.c`.

## Integration Points

- USB core discovers devices through `MODULE_DEVICE_TABLE(usb, products)` and binds them to `zaurus_driver`.
- `driver_info` pointers connect the USB ID table to usbnet minidriver behavior.
- `zaurus_bind()` and `blan_mdlm_bind()` plug into `usbnet_probe()` as bind callbacks.
- `zaurus_tx_fixup()` plugs into `usbnet_start_xmit()` as the transmit framing callback.
- `usbnet_cdc_unbind()` is used by the CDC-like variants for teardown of resources allocated by generic CDC binding.
- The device table comments explicitly note coordination with `cdc_ether` blacklisting for devices that falsely claim CDC Ethernet support.

## Risks

- Descriptor parsing in `blan_mdlm_bind()` advances by `buf[0]` without an explicit zero-length guard in this file. It assumes descriptors are well-formed enough that `bLength` is nonzero.
- The pseudo-MDLM accept path is intentionally narrow. Devices with similar but slightly different BLAN/SAFE descriptors will fail with `-ENODEV`.
- `zaurus_tx_fixup()` frees the original skb after `skb_copy_expand()`. Callers must use the returned skb and treat NULL as drop/aggregation behavior, which the usbnet TX path does.
- The bind path increases hard-header length and RX URB size to accommodate framing. Any mismatch with the actual RX framing implemented elsewhere can cause truncated packets or excessive allocation.
- The comments warn that Zaurus-like devices may share MAC addresses or lie about CDC conformance; relying on standard CDC Ethernet metadata can produce incorrect identity or behavior.
- Product table maintenance is sensitive. New CDC-claiming Zaurus-compatible IDs may also need exclusion from other CDC drivers to avoid binding conflicts.

## Test and Build Signals

- Build signals include successful compilation with `CONFIG_USB_USBNET`-style framework support and availability of CDC usbnet helper symbols.
- Module metadata should expose the USB device table and register the `zaurus` USB driver.
- Probe success should be observed for listed IDs, with usbnet registering a point-to-point network interface using Zaurus framing.
- Pseudo-MDLM tests should include valid BLAN and SAFE descriptors, duplicate descriptor rejection, bad GUID rejection, invalid detail length rejection, and unsupported data-capability rejection.
- TX tests should verify that outgoing frames receive a correct four-byte little-endian FCS and that skb expansion paths work for cloned or low-tailroom skbs.
- Integration tests should cover open/close, suspend/resume, disconnect, and compatibility with the generic usbnet CDC bind/unbind paths.

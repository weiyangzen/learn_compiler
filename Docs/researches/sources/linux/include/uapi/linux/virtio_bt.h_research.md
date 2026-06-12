# Research: sources/linux/include/uapi/linux/virtio_bt.h

## Purpose

`virtio_bt.h` defines the virtio Bluetooth device configuration ABI. It exposes feature bits and config layouts for vendor-specific HCI extensions and a second-generation config format.

## Important APIs/Data Structures

- Feature bits: `VIRTIO_BT_F_VND_HCI`, `VIRTIO_BT_F_MSFT_EXT`, `VIRTIO_BT_F_AOSP_EXT`, and `VIRTIO_BT_F_CONFIG_V2`.
- `enum virtio_bt_config_type` currently defines `VIRTIO_BT_CONFIG_TYPE_PRIMARY`.
- `enum virtio_bt_config_vendor` defines none, Zephyr, Intel, and Realtek vendor IDs.
- `struct virtio_bt_config` is a packed v1 config containing type, vendor, and Microsoft opcode.
- `struct virtio_bt_config_v2` adds an alignment byte and is selected by `VIRTIO_BT_F_CONFIG_V2`.

## Control Flow

A driver negotiates feature bits, then reads either the original packed config or the v2 config depending on `VIRTIO_BT_F_CONFIG_V2`. Vendor and extension feature bits inform which HCI vendor command paths may be used.

## Dependencies

The header includes `<linux/virtio_types.h>` for virtio integer types.

## Integration Points

- Consumed by virtio Bluetooth guest drivers and host/device emulators.
- Vendor constants integrate with vendor-specific HCI initialization paths.
- Microsoft and Android extension flags integrate with higher-level Bluetooth stack capability probing.

## Risks

The v1 config is packed and has less explicit alignment than v2. Drivers must select the correct structure based on feature negotiation. Vendor and extension flags advertise support but do not define full HCI command semantics here, so users must coordinate with Bluetooth stack expectations.

## Test/Build Signals

Build signals include UAPI compilation and struct-size checks for v1 and v2 config. Runtime validation should cover devices with and without `CONFIG_V2`, vendor ID reporting, Microsoft opcode handling, and feature-gated vendor extension initialization.

# Research: sources/linux/arch/sparc/include/asm/vio.h

## Purpose
Defines the SPARC64 virtual I/O transport contract used by sun4v logical-domain drivers. The header models control/data/error message tags, descriptor-ring formats, per-device payloads for virtual disk and virtual network traffic, and the driver/device state objects that glue VIO onto Linux device/driver infrastructure.

## Important APIs/Data Structures
- `struct vio_msg_tag`, `struct vio_ver_info`, `struct vio_dring_register`, `struct vio_dring_data`, and `struct vio_dring_hdr` define the common handshake and data-plane wire format.
- `struct vio_disk_attr_info`, `struct vio_disk_desc`, `struct vio_disk_vtoc`, `struct vio_disk_geom`, `struct vio_disk_devid`, and `struct vio_disk_efi` capture virtual-disk negotiation and request payloads.
- `struct vio_net_attr_info`, `struct vio_net_mcast_info`, `struct vio_net_desc`, and `struct vio_net_dext` model virtual-network capabilities, checksumming, multicast, and LSO metadata.
- `struct vio_dring_state`, `struct vio_vcc`, `struct vio_dev`, `struct vio_driver`, `struct vio_driver_ops`, and `struct vio_driver_state` are the main in-kernel data structures used by VIO bus drivers.
- Inline helpers `vio_net_ext()`, `vio_dring_cur()`, `vio_dring_next()`, and `vio_dring_prev()` encapsulate descriptor layout and ring traversal.
- Registration helpers such as `vio_register_driver()` plus casting helpers `to_vio_driver()` and `to_vio_dev()` connect the abstraction to the Linux driver core.

## Control Flow
VIO clients exchange version and attribute messages, optionally register descriptor rings, and then move into RDX completion and steady-state packet/descriptor traffic. The `VIO_HS_*` state bits in `struct vio_driver_state` show that the protocol is staged rather than free-form: version negotiation, attribute exchange, dring registration, and reciprocal ready signals must complete before the channel is considered live.

## Dependencies
Depends on generic kernel types plus `<asm/ldc.h>` for the Logical Domain Channel transport and `<asm/mdesc.h>` for machine-description/device-discovery support. The transport cookies embedded in several structures come directly from LDC.

## Integration Points
Consumed by `arch/sparc` VIO bus and endpoint drivers, especially sun4v LDOM networking, disk, and console implementations. The Linux device model integration is explicit through embedded `struct device`, `struct device_driver`, and match-table style fields in `struct vio_dev` and `struct vio_driver`.

## Risks
This header encodes ABI and on-wire layout, so field ordering, packing assumptions, and version-specific transfer-mode semantics are high risk. The comment noting that `VIO_DRING_MODE` changed meaning in protocol version 1.2 is a concrete compatibility hazard. Ring indexing helpers also assume consistent producer/consumer discipline in the callers.

## Test/Build Signals
Build signal is indirect: the header is included by VIO/LDC implementation units and exported driver-facing code. No standalone tests exist here; validation comes from successful compilation of VIO drivers and runtime handshake/data-path interoperability on sun4v systems.

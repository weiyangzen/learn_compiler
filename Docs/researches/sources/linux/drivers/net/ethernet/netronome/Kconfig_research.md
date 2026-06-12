# Research: sources/linux/drivers/net/ethernet/netronome/Kconfig

## Purpose
This Kconfig file declares the Netronome Ethernet vendor menu and selectable features for the NFP4000/NFP6000 driver family. It controls whether the NFP driver and optional app/offload features are visible and built.

## Important APIs/Data Structures
The key symbols are `NET_VENDOR_NETRONOME`, `NFP`, `NFP_APP_FLOWER`, `NFP_APP_ABM_NIC`, `NFP_NET_IPSEC`, and `NFP_DEBUG`. `NFP` is the central tristate driver symbol. The app and feature symbols are booleans gated by `NFP` and relevant networking subsystems.

## Control Flow
Kconfig control flow starts with the vendor boolean, enters `if NET_VENDOR_NETRONOME`, exposes the base `NFP` driver only when dependencies such as `PCI_MSI`, VXLAN compatibility, and TLS-device compatibility are met, then exposes app features for Flower and ABM, IPsec offload, and debug support. Defaults enable Flower, ABM, and IPsec when their dependencies are met.

## Dependencies
`NFP` depends on `PCI_MSI`, `VXLAN || VXLAN=n`, and `TLS && TLS_DEVICE || TLS_DEVICE=n`, and selects `NET_DEVLINK`, `CRC32`, and `DIMLIB`. `NFP_APP_FLOWER` and `NFP_APP_ABM_NIC` depend on `NET_SWITCHDEV`. `NFP_NET_IPSEC` depends on `XFRM_OFFLOAD`. `NFP_DEBUG` depends on `NFP`.

## Integration Points
The symbols defined here feed the Netronome Makefiles, especially `CONFIG_NFP`, `CONFIG_NFP_APP_FLOWER`, `CONFIG_NFP_APP_ABM_NIC`, `CONFIG_NFP_NET_IPSEC`, and `CONFIG_NFP_DEBUG`. They also determine which driver code is present in the single `nfp.ko` object.

## Risks
Defaulting app offloads to `y` means firmware-dependent features can be compiled in even when unsupported at runtime; the C code must still detect capabilities. Dependency expressions for VXLAN/TLS intentionally avoid forcing those subsystems on but must remain aligned with code references. Debug support explicitly warns about performance impact.

## Test/Build Signals
Build signals include menuconfig visibility under the Netronome vendor menu, `CONFIG_NFP=m/y` producing the NFP object, and app objects appearing only when their symbols and dependencies are enabled. Runtime signals are feature-specific: devlink availability for NFP, switchdev support for Flower/ABM, IPsec offload paths only with compatible firmware, and debugfs/sanity checks only under `NFP_DEBUG`.

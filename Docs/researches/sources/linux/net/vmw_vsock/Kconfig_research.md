# Research: sources/linux/net/vmw_vsock/Kconfig

## Purpose
This Kconfig file defines the selectable Virtual Socket protocol family and the hypervisor-specific transports under `net/vmw_vsock`. It lets kernel builds include the AF_VSOCK core, diagnostic netlink support, loopback support, VMware VMCI, virtio, virtio-common, and Hyper-V socket transports as built-ins or modules.

## Important APIs/Data Structures
- `config VSOCKETS`: root tristate for the AF_VSOCK protocol family and the `vsock` module.
- `config VSOCKETS_DIAG`: sock_diag monitoring support for PF_VSOCK, dependent on `VSOCKETS`.
- `config VSOCKETS_LOOPBACK`: loopback transport; selects `VIRTIO_VSOCKETS_COMMON`.
- `config VMWARE_VMCI_VSOCKETS`: VMware VMCI transport, dependent on `VSOCKETS` and `VMWARE_VMCI`.
- `config VIRTIO_VSOCKETS`: virtio transport, dependent on `VSOCKETS` and `VIRTIO`; selects common virtio-vsock code.
- `config VIRTIO_VSOCKETS_COMMON`: hidden shared library module for virtio-derived transports.
- `config HYPERV_VSOCKETS`: Hyper-V transport, dependent on `VSOCKETS` and `HYPERV_VMBUS`.

## Control Flow
Configuration flow is declarative. Enabling `VSOCKETS` exposes the core socket protocol. Transport configs depend on the core and their host bus or hypervisor support. Virtio and loopback select `VIRTIO_VSOCKETS_COMMON`, ensuring shared packet/credit code is available whenever those transports are built.

## Dependencies
The file depends on broader kernel Kconfig symbols: `VMWARE_VMCI`, `VIRTIO`, `HYPERV_VMBUS`, and optional module support. It coordinates with the local `Makefile`, where these symbols map directly to object/module targets.

## Integration Points
The user-visible module names promised here must match the build products in `Makefile`: `vsock`, `vsock_diag`, `vsock_loopback`, `vmw_vsock_vmci_transport`, `vmw_vsock_virtio_transport`, `vmw_vsock_virtio_transport_common`, and `hv_sock`. Runtime integration occurs through each transport registering with the AF_VSOCK core.

## Risks
Mis-specified dependencies can produce link-time failures or selectable transports without required bus APIs. The hidden `VIRTIO_VSOCKETS_COMMON` option is central for shared virtio code; forgetting to select it in a new virtio-like transport would break symbols exported from `virtio_transport_common.c`.

## Test/Build Signals
Useful build signals are Kconfig resolution and module compilation for each tristate combination. Specific smoke checks include enabling only `VSOCKETS`, enabling `VSOCKETS_DIAG`, enabling virtio or loopback and confirming `VIRTIO_VSOCKETS_COMMON` is selected, and enabling VMware or Hyper-V transports only when their dependency symbols are available.

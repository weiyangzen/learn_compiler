# Research: sources/linux/net/vmw_vsock/Makefile

## Purpose
This Makefile maps the vsock Kconfig symbols to kernel objects and modules. It composes the core AF_VSOCK module, diagnostic module, and the transport-specific modules from their source files.

## Important APIs/Data Structures
- `obj-$(CONFIG_VSOCKETS) += vsock.o`: builds the protocol-family core.
- `vsock-y += af_vsock.o af_vsock_tap.o vsock_addr.o`: core object composition.
- `vsock-$(CONFIG_BPF_SYSCALL) += vsock_bpf.o`: optional BPF sockmap support.
- `vsock_diag-y += diag.o`: sock_diag support module.
- `vmw_vsock_vmci_transport-y`: VMCI transport plus notification helpers.
- `vmw_vsock_virtio_transport-y`, `vmw_vsock_virtio_transport_common-y`, `hv_sock-y`: virtio, virtio-common, and Hyper-V transport modules.

## Control Flow
Kbuild expands each `obj-*` line according to the selected Kconfig symbols. Composite module lines then define which object files are linked into each module. The core `vsock.o` always includes address, tap, and protocol-family logic; BPF logic is conditionally added.

## Dependencies
The Makefile depends on symbol choices made by `Kconfig`. The VMCI module requires helper implementation files not in this work item (`vmci_transport_notify.c` and `vmci_transport_notify_qstate.c`). The loopback module is referenced by config but its implementation is outside this listed subset.

## Integration Points
The resulting modules provide the runtime registration points used by the AF_VSOCK core. `af_vsock.c` exports transport registration functions; `virtio_transport.c`, `hyperv_transport.c`, and `vmci_transport.c` build as separate modules that call those functions.

## Risks
Build breakage can occur if Kconfig selects a composite module without all required object files present. Optional BPF inclusion means the core module has two build shapes and must remain valid with and without `CONFIG_BPF_SYSCALL`.

## Test/Build Signals
Build signals are successful Kbuild compilation for each module target and link resolution of exported vsock symbols. Useful combinations include `CONFIG_VSOCKETS=m`, `CONFIG_VSOCKETS_DIAG=m`, `CONFIG_VIRTIO_VSOCKETS=m`, `CONFIG_VMWARE_VMCI_VSOCKETS=m`, and `CONFIG_HYPERV_VSOCKETS=m`, plus a build with `CONFIG_BPF_SYSCALL` toggled.

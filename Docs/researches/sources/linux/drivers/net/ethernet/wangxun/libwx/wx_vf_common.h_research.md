# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_vf_common.h

## Purpose
`wx_vf_common.h` declares the shared VF netdevice lifecycle API consumed by VF-specific drivers.

## important APIs/data structures
The header declares suspend, shutdown, resume, remove, IRQ request, API negotiation, reset, Rx mode, full VF configuration, set-MAC, watchdog link update, open, close, and service initialization functions. These functions operate on `struct wx`, `struct pci_dev`, `struct device`, and `struct net_device`.

## control flow
The header has no direct control flow. It defines the boundary used by VF probe/remove/PM paths and netdevice operations.

## Dependencies
Consumers must already have declarations for kernel device types and `struct wx`. Implementations live in `wx_vf_common.c` and depend on the lower-level VF functions from `wx_vf.c`/`wx_vf_lib.c`.

## integration points
`ngbevf_main.c` uses this header to attach common VF behavior to PCI driver callbacks, PM ops, shutdown, remove, and `net_device_ops`.

## Risks
Because the header exposes high-level lifecycle functions, changing prototypes affects all VF drivers. It intentionally hides error-unwind details in the implementation, so callers must follow the expected probe/open/remove ordering.

## test/build signals
Successful VF driver compilation verifies prototype consistency. Runtime signals are successful netdevice registration and VF open/close using the declared operations.

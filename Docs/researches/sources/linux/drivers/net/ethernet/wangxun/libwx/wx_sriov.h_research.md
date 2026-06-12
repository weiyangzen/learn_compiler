# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_sriov.h

## Purpose
`wx_sriov.h` is the shared PF-side SR-IOV interface for Wangxun drivers. It exposes the functions and event-mask helpers needed by PF drivers to configure VFs and process VF mailbox events.

## important APIs/data structures
The header defines `WX_VF_ENABLE_CHECK()`, `WX_VF_NUM_GET()`, and `WX_VF_ENABLE` for decoding VF configuration event masks. It declares `wx_disable_sriov()`, `wx_pci_sriov_configure()`, `wx_msg_task()`, `wx_disable_vf_rx_tx()`, `wx_ping_all_vfs_with_link_status()`, and `wx_set_all_vfs()`.

## control flow
The header has no runtime control flow, but it defines the callable boundary between PF modules and `wx_sriov.c`. PF probe paths install `wx_pci_sriov_configure()` in the PCI driver, interrupt paths call `wx_msg_task()`, and device down/link paths call the notification or VF disable helpers.

## Dependencies
The declarations require `struct wx`, `struct pci_dev`, and `bool` definitions from surrounding includes in users. The bitfield macros assume Linux `FIELD_GET()`, `BIT()`, and `GENMASK()` are visible through included kernel headers.

## integration points
`ngbe_main.c` and `txgbe_main.c` include this header for SR-IOV PCI callbacks and VF lifecycle helpers. Their mailbox-capable interrupt paths also depend on this header to call `wx_msg_task()`.

## Risks
The event-mask macros assume VF indexes fit in bits 0..5 and the enable bit is bit 31. Any device generation with more than 64 VFs or a different event encoding would need a header-level contract update.

## test/build signals
Build coverage comes from any PF driver using `.sriov_configure = wx_pci_sriov_configure`. Runtime signals are successful sysfs `sriov_numvfs` writes and mailbox interrupt handling without unresolved symbols.

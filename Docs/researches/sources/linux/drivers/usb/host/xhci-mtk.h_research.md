# Research: sources/linux/drivers/usb/host/xhci-mtk.h

## Purpose

`xhci-mtk.h` defines MediaTek-specific xHCI host state, IPPC register layout, and bandwidth scheduler metadata used by `xhci-mtk.c` and the MediaTek scheduler implementation.

## Important APIs/Data Structures

- `BULK_CLKS_NUM` and `BULK_VREGS_NUM` define the fixed bulk resource counts used by the platform driver.
- `struct mu3h_sch_tt` tracks transaction-translator bandwidth for full-/low-speed endpoints behind high-speed hubs.
- `struct mu3h_sch_bw_info` records per-microframe bus bandwidth consumption for a scheduling domain.
- `struct mu3h_sch_ep_info` represents one scheduled endpoint, including ESIT, budget, TT association, endpoint type, speed, offset/repeat/pkts/cs count, and a flexible bandwidth budget table.
- `struct mu3c_ippc_regs` maps MediaTek SSUSB IP power/clock/port-control registers.
- `struct xhci_hcd_mtk` is the top-level MediaTek private object attached to the platform device.
- `hcd_to_mtk()` maps a USB HCD back to the MediaTek private state.
- Scheduler API prototypes expose init/exit and endpoint/bandwidth hooks to the platform glue.

## Control Flow

This header does not execute control flow directly. Its structs are filled during MediaTek probe and HCD setup. The scheduler structures are populated by scheduler code when endpoints are added, bandwidth is checked, or allocations are reset. The IPPC register layout is used by host enable/disable/configuration paths to read port capabilities and alter power state.

## Dependencies

The header includes `linux/clk.h`, `linux/hashtable.h`, `linux/regulator/consumer.h`, and `xhci.h`. It relies on USB core types such as `struct usb_hcd`, `struct usb_device`, and `struct usb_host_endpoint`, plus xHCI endpoint context conventions for reserved scheduling fields.

## Integration Points

`xhci-mtk.c` uses `struct xhci_hcd_mtk`, `struct mu3c_ippc_regs`, and resource constants directly. The scheduler implementation uses `mu3h_sch_*` structures and exports the functions declared here to the HCD override table. Generic xHCI code observes MediaTek quirks such as `XHCI_MTK_HOST` set by the platform file.

## Risks

The IPPC register struct must match hardware layout exactly; incorrect padding or port array sizing would cause wrong MMIO accesses. The scheduler metadata embeds hardware scheduling details in endpoint context reserved fields, so producer and consumer code must agree on meaning. The flexible array in `mu3h_sch_ep_info` requires careful allocation sizing.

## Test/Build Signals

Compilation validates type visibility between MediaTek glue and scheduler code. Functional signals are successful endpoint scheduling under periodic/isochronous load, correct TT bandwidth accounting for FS/LS devices, and stable probe/suspend paths that access IPPC registers without faults.

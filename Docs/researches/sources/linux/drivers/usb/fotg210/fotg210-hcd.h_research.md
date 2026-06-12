# Research: sources/linux/drivers/usb/fotg210/fotg210-hcd.h

## Purpose

`fotg210-hcd.h` defines the host-mode private ABI for the FOTG210 EHCI-like controller driver. It contains the host controller register map, hardware descriptor formats, driver-private scheduling structures, root-hub and timer state, endian/MMIO helpers, and constants used by `fotg210-hcd.c`. The header is not a public userspace API; it is the internal contract between the HCD implementation and the hardware.

## Important APIs and Data Structures

The main state object is `struct fotg210_hcd`. It is embedded in `struct usb_hcd.hcd_priv` and stores capability/operational register pointers, root-hub state, spinlock, async and periodic schedule heads, unlink queues, hrtimer state, DMA pools, periodic frame-list memory, root-port bitmaps, controller command shadow, debug/statistics state, and a pointer back to the shared `struct fotg210`.

Important enums are `enum fotg210_rh_state` and `enum fotg210_hrtimer_event`. Root-hub states below `FOTG210_RH_RUNNING` mean the controller should not be doing DMA. The hrtimer enum indexes timeout arrays and handler tables in the C file, so ordering is semantically significant.

The register map is split into `struct fotg210_caps` and `struct fotg210_regs`. `fotg210_caps` models EHCI capability registers such as `hc_capbase`, `hcs_params`, and `hcc_params`. `fotg210_regs` models operational registers such as `command`, `status`, `intr_enable`, `frame_index`, `frame_list`, `async_next`, `port_status`, OTG status registers, and the global interrupt mask register.

Hardware transfer structures mirror EHCI descriptor layouts:

- `struct fotg210_qtd` describes control, bulk, and interrupt transfer descriptors with next pointers, token, buffer page pointers, DMA address, software list node, URB pointer, and transfer length.
- `struct fotg210_qh_hw` is the hardware-visible queue-head layout with endpoint information and qTD overlay fields.
- `struct fotg210_qh` wraps `fotg210_qh_hw` with software state for async and interrupt schedules, dummy qTD handling, unlink state, bandwidth fields, TT fields, and toggle/error tracking.
- `struct fotg210_itd` describes high-speed isochronous transfer descriptors and tracks owning URB, stream, frame, page index, and packet indexes.
- `struct fotg210_iso_stream` and `struct fotg210_iso_sched` hold per-endpoint isochronous scheduling state and per-URB schedule preparation data.
- `struct fotg210_fstn` is defined for EHCI FSTN nodes, although the C file does not implement full FSTN scheduling.
- `union fotg210_shadow` mirrors periodic-frame-list entries in software and can point at QHs, iTDs, FSTNs, or raw hardware next pointers.

Inline APIs include `hcd_to_fotg210()`, `fotg210_to_hcd()`, `fotg210_get_speed()`, `fotg210_port_speed()`, `fotg210_readl()`, `fotg210_writel()`, `cpu_to_hc32()`, `hc32_to_cpu()`, `hc32_to_cpup()`, and `fotg210_read_frame_index()`.

## Control Flow

The header itself does not execute control flow, but it shapes all host-side control flow. Probe code initializes `struct fotg210_hcd` fields and maps `caps` and `regs` to the shared MMIO base. Schedule construction fills `fotg210_qtd`, `fotg210_qh`, and `fotg210_itd` instances according to the bitfields defined here. Interrupt and hrtimer paths use the enum values and state fields to move QHs through linked, unlinking, idle, and completing states.

Register bit definitions drive the controller lifecycle. `CMD_RUN`, `CMD_RESET`, `CMD_ASE`, `CMD_PSE`, and `CMD_IAAD` control run/reset and schedule enables. `STS_INT`, `STS_ERR`, `STS_IAA`, `STS_FATAL`, and `STS_PCD` define interrupt causes. `PORT_CONNECT`, `PORT_PE`, `PORT_RESET`, `PORT_SUSPEND`, `PORT_RESUME`, `PORT_CSC`, and `PORT_PEC` define root-port status and change handling.

Descriptor-control macros determine how software builds hardware rings. `QTD_NEXT()`, `QH_NEXT()`, `FOTG210_LIST_END()`, `Q_NEXT_TYPE()`, and `QTD_MASK()` encode hardware next pointers and type tags. Token macros such as `QTD_STS_ACTIVE`, `QTD_STS_HALT`, `QTD_STS_DBE`, `QTD_STS_BABBLE`, `QTD_STS_XACT`, `QTD_LENGTH()`, `QTD_PID()`, and `IS_SHORT_READ()` drive completion decoding and queue cleanup.

## Dependencies

The header depends on Linux kernel USB and EHCI debug-port definitions, including `linux/usb/ehci-dbgp.h` and types expected from the including C file or kernel headers (`struct usb_hcd`, `struct urb`, `struct usb_device`, `struct usb_host_endpoint`, `struct clk`, `struct dma_pool`, `struct hrtimer`, `spinlock_t`, `ktime_t`, `dma_addr_t`, and list types).

The endian helpers currently force little-endian MMIO and descriptor handling: `fotg210_big_endian_mmio()` and `fotg210_big_endian_capbase()` return zero, `fotg210_readl()`/`fotg210_writel()` call normal `readl()`/`writel()`, and host-controller descriptor values are converted with little-endian helpers. The comments retain EHCI big-endian design language, but this FOTG210 variant is hard-wired to little-endian behavior.

## Integration Points

`fotg210-hcd.c` is the direct consumer. The shared `fotg210.h` provides the parent `struct fotg210`, while this header defines the HCD-specific view of the same MMIO space. The USB core interacts indirectly through the HCD callbacks that consume these structures.

The header also exposes root-hub speed mapping with `fotg210_port_speed()`. It reads `OTGCSR_HOST_SPD_TYP` and maps controller-specific speed encoding into USB hub status bits, making it part of root-hub status reporting.

DMA pool allocation and coherent periodic-list allocation in the C file depend on descriptor alignment and page-crossing assumptions declared here: qTDs and QHs are 32-byte aligned, iTDs and FSTNs are 32/64-byte aligned as declared, and descriptors cannot cross 4 KiB boundaries in the DMA pools.

## Risks

The enum and array ordering contract is fragile. `enum fotg210_hrtimer_event` must stay in sync with `event_delays_ns[]` and `event_handlers[]` in the C file. Reordering or inserting events without updating those arrays would dispatch the wrong handler or use the wrong timeout.

Several comments and identifiers are inherited from EHCI and mention features that are simplified or disabled here. For example, big-endian support macros are present but return little-endian behavior, and FSTN structures exist though scheduling support is limited. Future changes could assume generic EHCI behavior that this variant does not implement.

The register layout is hardware-critical. Incorrect offsets, bit masks, or type tags can cause wrong MMIO writes or malformed DMA descriptors. Since the C file writes these values directly to hardware-visible memory, compile success does not prove runtime correctness.

`FOTG210_MAX_ROOT_PORTS` is one. Any attempt to use the same HCD logic on a multi-port variant would need a careful audit of root-port arrays, bitmaps, and `port_status` handling.

The DMA descriptor fields are expressed with 32-bit low address parts plus high buffer-page fields. Schedule-base register writes in the C file use 32-bit values, so platform DMA masks and allocation constraints are part of correctness.

## Test and Build Signals

Build signals include successful compilation of `fotg210-hcd.c` with this header, sparse/endian checking of `__hc32` and `__hc16`, and no struct layout/alignment warnings from DMA-pool users.

Runtime signals are indirect: a working probe confirms capability/operational offsets, descriptor constants, and endian helpers are coherent enough for the controller to halt, reset, run, enumerate the root hub, and complete URBs. Debugfs schedule dumps and the `uframe_periodic_max` sysfs path exercise many descriptor and schedule fields defined in this header.

Targeted tests should include queue descriptor construction, short-read cleanup, TT-buffer clearing, periodic bandwidth accounting, port reset/status reporting, and controller removal while queues are active. These tests need hardware or a faithful MMIO/DMA model because the header primarily defines hardware contracts.

# Research: sources/linux/drivers/usb/gadget/udc/cdns2/cdns2-gadget.h

## Purpose
`cdns2-gadget.h` is the private hardware and state definition header for the Cadence USBHS-DEV gadget controller. It describes the memory-mapped register blocks for endpoint 0, non-control endpoints, USB/global interrupt handling, common USB control, and ADMA. It also defines the transfer-ring/TRB format and the driver-private endpoint, request, and controller objects used by the CDNS2 gadget implementation.

## Important APIs and Data Structures
The register layouts are `struct cdns2_ep0_regs`, `struct cdns2_epx_base`, `struct cdns2_epx_regs`, `struct cdns2_interrupt_regs`, `struct cdns2_usb_regs`, and `struct cdns2_adma_regs`. Their paired bit masks define EP0 control/status bits, endpoint type/stall/valid controls, USB interrupt sources, LPM/remote-wakeup controls, speed control, CPU reset/wakeup bits, and ADMA endpoint command/status/interrupt bits.

The transfer model is built around `struct cdns2_trb` and `struct cdns2_ring`. TRBs carry a 32-bit buffer pointer, length/burst fields, and control bits such as cycle, toggle, chain, IOC, ISP, and type. Rings track DMA address, free TRBs, producer/consumer cycle state, and enqueue/dequeue indices. Constants such as `TRBS_PER_SEGMENT`, `TR_SEG_SIZE`, `MAX_TRB_LENGTH`, `MAX_ISO_SIZE`, and `TRB_BUFF_LEN_UP_TO_BOUNDARY()` encode controller limits and the 4 KB boundary rule for ISO buffers.

Driver state is represented by `struct cdns2_endpoint`, `struct cdns2_request`, and `struct cdns2_device`. Endpoints embed a generic `usb_ep`, pending/deferred request lists, ring state, endpoint identity, transfer type, buffering and burst tuning, ring-full/deferred flags, and WA1 workaround state. Requests embed `usb_request` and track their TRB span. The device object embeds `usb_gadget`, register bases, DMA pool, EP0 setup/request state, endpoint array, supported-endpoint bitmap, pending status work, wakeup/LPM flags, and on-chip buffer sizing.

The header declares the cross-file CDNS2 gadget entry points: TRB address conversion, endpoint selection, request allocation/free/dequeue/giveback, EP0 setup/interrupt helpers, suspend/resume, gadget init/remove, register bit helper, and endpoint halt handling.

## Control Flow
This header does not execute runtime flow by itself. It defines the state machine and hardware vocabulary used by the implementation files. Typical flow is: PCI or platform glue allocates and fills `struct cdns2_device`; `cdns2_gadget_init()` maps register sub-blocks and registers the gadget; endpoint enable/config code programs `cdns2_epx_regs` and ADMA fields; queued `cdns2_request` objects are converted into TRBs on `cdns2_ring`; interrupts consult USB/ADMA status registers and complete or defer requests; EP0 transitions through setup, data, and status stages using `CDNS2_SETUP_STAGE`, `CDNS2_DATA_STAGE`, and `CDNS2_STATUS_STAGE`.

## Dependencies
The file depends on Linux USB gadget core types from `<linux/usb/gadget.h>` and DMA direction types from `<linux/dma-direction.h>`. It assumes Linux bit helpers such as `BIT()` and `GENMASK()`, endian annotations and access conventions for `__le16`/`__le32`, DMA addresses, work structs, spinlocks, lists, and DMA pools. It is tightly coupled to CDNS2 implementation files that include it, especially the gadget implementation, PCI glue, and trace support.

## Integration Points
The main integration boundary is the generic USB gadget API through `struct usb_gadget`, `struct usb_ep`, and `struct usb_request`. The hardware integration boundary is the controller register map and ADMA transfer ring format. The trace header reads `struct cdns2_endpoint`, `struct cdns2_request`, `struct cdns2_trb`, and register fields directly, so changes to these layouts affect observability. Glue drivers such as `cdns2-pci.c` fill `regs`, `irq`, `eps_supported`, and on-chip buffer sizes before calling `cdns2_gadget_init()`.

## Risks
The register structures are packed and aligned to mirror hardware; field offset mistakes would corrupt hardware programming. TRB and ring constants are controller contract values, so changing segment size, boundary assumptions, cycle-bit handling, or ISO reserved TRBs risks DMA stalls or data corruption. Endpoint indexing is encoded in `CDNS2_ENDPOINTS_NUM` and `CDNS2_IF_EP_EXIST()`, making bitmap direction semantics important. The header stores only 32-bit TRB buffer fields, so assumptions about DMA address width must match the controller and implementation. WA1 fields signal a hardware workaround path that is easy to break if ring handling is refactored without preserving workaround state.

## Test and Build Signals
Build coverage comes from compiling the CDNS2 gadget objects that include this header. Useful warning signals are structure packing/offset warnings, missing prototypes, endian conversion warnings, and tracepoint type mismatches. Runtime signals include successful gadget registration, enumeration through EP0, bulk/interrupt/ISO request completion through ADMA rings, tracepoint decoding of TRBs and endpoint IRQs, suspend/resume behavior, and absence of DMA descriptor errors such as DESCMIS, TRBERR, OUTSMM, or ISOERR.

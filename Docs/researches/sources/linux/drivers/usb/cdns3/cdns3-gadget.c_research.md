# Research: sources/linux/drivers/usb/cdns3/cdns3-gadget.c

## Purpose
This file implements the Cadence CDNS3 USB gadget role. It manages gadget registration, endpoint discovery and configuration, request allocation/queueing/dequeueing, TRB ring programming, transfer completion, endpoint stall handling, device interrupts, controller workarounds, and role-driver integration with the shared Cadence DRD core.

## Important APIs and Data Structures
Cross-file APIs include `cdns3_set_register_bit()`, `cdns3_ep_addr_to_index()`, `cdns3_trb_virt_to_dma()`, `cdns3_next_request()`, `cdns3_select_ep()`, `cdns3_allocate_trb_pool()`, `cdns3_hw_reset_eps_config()`, `cdns3_allow_enable_l1()`, `cdns3_get_speed()`, `cdns3_set_hw_configuration()`, `cdns3_rearm_transfer()`, `cdns3_ep_config()`, `cdns3_gadget_ep_alloc_request()`, `cdns3_gadget_ep_free_request()`, `cdns3_gadget_ep_dequeue()`, `cdns3_gadget_giveback()`, `cdns3_gadget_ep_set_halt()`, `__cdns3_gadget_wakeup()`, and `cdns3_gadget_init()`. Core structures are `struct cdns3_device`, `struct cdns3_endpoint`, `struct cdns3_request`, `struct cdns3_trb`, and `struct cdns3_aligned_buf`.

## Control Flow
`cdns3_gadget_init()` registers a device-role driver with the DRD core. Starting the role sets a 32-bit DMA mask, powers gadget mode, allocates `struct cdns3_device`, initializes endpoints from capability registers, creates the TRB DMA pool, allocates setup and ZLP buffers, registers the USB gadget, and requests a shared threaded IRQ. Endpoint enable configures hardware registers, allocates a transfer ring, resets endpoint state, enables interrupts, and initializes producer/consumer cycle state. Request queueing maps buffers, handles alignment workarounds, places requests on pending or deferred lists, emits TRBs, rings DRDY/ERDY, and completion walks hardware-consumed TRBs before giveback. USB interrupts handle connect, disconnect, suspend, resume, and reset; endpoint interrupts handle TRBERR, IOC, ISP, IOT, stream PRIME/MD_EXIT, DESCMIS, stalls, and controller-version workarounds.

## Dependencies
The file depends on Linux USB gadget core APIs, DMA pools and DMA mapping, scatterlist support, workqueues, threaded IRQs, runtime PM, firmware properties, Cadence `core.h`, `drd.h`, `gadget-export.h`, `cdns3-gadget.h`, and `cdns3-trace.h`.

## Integration Points
The shared Cadence DRD core calls this role driver's start, stop, suspend, and resume hooks. The USB gadget framework calls the installed `usb_gadget_ops` and `usb_ep_ops`. `cdns3-ep0.c` supplies EP0 setup/configuration behavior and shares request/stall helpers. Platform drivers provide resources and PM policy through the common CDNS3 platform core.

## Risks
Correctness depends on TRB ring cycle-bit ownership, producer/dequeue indexes, link TRBs, memory barriers, and hardware version-specific workarounds. Older controller revisions require WA1 stale-TRB guarding and WA2 descriptor-missing buffers for OUT endpoints. Endpoint configuration must happen before hardware SET_CONFIGURATION because Cadence IP limits post-configuration changes. On-chip buffer accounting, stream handling, isochronous interval duplication, alignment buffers, and stall/dequeue races are all high-risk paths.

## Test and Build Signals
Build requires `USB_CDNS3_GADGET`, and trace coverage optionally requires `CONFIG_TRACING`. Runtime signals include gadget registration, enumeration at FS/HS/SS, correct endpoint autoconfiguration, bulk/interrupt/isochronous transfers, scatter-gather on DEV_VER_V2 or later, streams in SuperSpeed bulk mode, request dequeue and halt/wedge behavior, suspend/resume callbacks, remote wakeup, and absence of TRBERR/DESCMIS loops under traffic.

# Research: sources/linux/drivers/usb/cdns3/cdnsp-gadget.c

## Purpose
This file is the main CDNSP gadget driver implementation. It initializes and tears down the device-side controller, registers the USB gadget with the UDC core, manages endpoint enable/disable and request queue/dequeue operations, handles controller start/stop/reset, performs slot and endpoint configuration commands, and bridges CDNS role switching to the gadget role.

## Important APIs/Data Structures
Externally visible functions include `cdnsp_port_speed()`, `cdnsp_port_state_to_neutral()`, `cdnsp_find_next_ext_cap()`, `cdnsp_set_link_state()`, `cdnsp_halt()`, `cdnsp_died()`, `cdnsp_reset()`, `cdnsp_ep_enqueue()`, `cdnsp_ep_dequeue()`, `cdnsp_wait_for_cmd_compl()`, `cdnsp_halt_endpoint()`, `cdnsp_reset_device()`, `cdnsp_alloc_streams()`, `cdnsp_disable_slot()`, `cdnsp_enable_slot()`, `cdnsp_setup_device()`, `cdnsp_set_usb2_hardware_lpm()`, `cdnsp_gadget_giveback()`, `cdnsp_update_erst_dequeue()`, gadget suspend/resume/disconnect helpers, `cdnsp_irq_reset()`, and `cdnsp_gadget_init()`. It defines `usb_ep_ops` and `usb_gadget_ops` tables for UDC integration.

## Control Flow
Initialization enters through `cdnsp_gadget_init()`, which registers a `cdns_role_driver`; role start calls `__cdnsp_gadget_init()`. That allocates `struct cdnsp_device`, setup buffer, hardware/memory state through `cdnsp_gen_setup()` and `cdnsp_mem_init()`, endpoint objects, the gadget UDC, and a threaded IRQ. Gadget `udc_start` calls `cdnsp_run()` to select speed, prepare ports, start the controller, and enable interrupts. Endpoint enable builds endpoint context and issues configure-endpoint commands; queue maps requests and delegates TRB construction to ring helpers. Stop paths disable ports/slot, halt the controller, clear interrupts, consume events, and reset command-ring state.

## Dependencies
The file depends on Linux DMA, polling, runtime power, IRQ, PCI, DMI, and USB gadget APIs plus local `core.h`, role/export headers, DRD helpers, `cdnsp-gadget.h`, and tracing. It calls memory helpers in `cdnsp-mem.c`, ring helpers in `cdnsp-ring.c`, and EP0 helpers in `cdnsp-ep0.c`.

## Integration Points
It is the central integration layer between the Cadence role framework (`struct cdns`), USB gadget core (`usb_add_gadget_udc()`, `usb_gadget_ops`, `usb_ep_ops`), controller registers, command/event rings, and EP0 setup handling. PCI glue assigns `cdns->gadget_init = cdnsp_gadget_init`.

## Risks
Controller state transitions are tightly coupled to hardware register ordering and polling timeouts. Endpoint disable must stop rings, remove pending requests, invalidate queued events, update input contexts, and free rings without racing IRQ handling. Suspend/resume and pullup disable IRQ handling around VBUS changes. Command-completion waiting marks the controller dying on timeout.

## Test/Build Signals
Build signals include successful linkage of gadget ops, role-driver callbacks, IRQ handlers, and helper prototypes. Runtime signals include UDC registration, successful enumeration at selected maximum speed, endpoint enable/disable under composite functions, request completion/giveback, suspend/resume callbacks, pullup VBUS transitions, and clean gadget removal.

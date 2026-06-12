# Research: sources/linux/drivers/usb/gadget/udc/renesas_usb3.c

## Purpose
Implements the Renesas USB3.0 peripheral controller UDC for R-Car Gen3, R-Car E3/RZ-G2E style variants, and RZ/V2M. It exposes a SuperSpeed-capable USB gadget, manages endpoint RAM mapping and optional dedicated DMA, handles USB2/USB3 connection state, and integrates dual-role mode selection through extcon, role switch, debugfs, sysfs, and RZ/V2M DRD reset support.

## Important APIs/Data Structures
- `struct renesas_usb3` is the main controller state, holding register windows, DRD register access, reset, gadget driver, extcon and role-switch objects, endpoint array, DMA setting areas, EP0 request, speed/role/test-mode flags, and SoC quirk flags.
- `struct renesas_usb3_ep` wraps `usb_ep` with pipe number, queue, RAM map value, direction, halt/wedge state, start state, and assigned DMA setting area.
- `struct renesas_usb3_dma` and `struct renesas_usb3_prd` model the four DMA setting areas and their physical region descriptor tables.
- `renesas_usb3_priv_*` describes per-compatible RAM sizing, VBUS workaround, and RZ/V2M register layout behavior.
- `renesas_usb3_ep_ops` implements endpoint enable/disable, queue/dequeue, halt/wedge, allocation/free, and FIFO flush.
- `renesas_usb3_gadget_ops` implements UDC start/stop, pullup, frame query, and self-powered status.
- `renesas_usb3_role_switch_set()` and `renesas_usb3_role_switch_get()` integrate with the USB role switch framework.

## Control Flow
Probe matches SoC private data, maps registers, builds endpoint objects from available RAM, assigns RAM map values, requests the main IRQ, optionally requests the RZ/V2M DRD IRQ from the parent, registers extcon and role-switch plumbing, allocates EP0 and DMA PRD resources, deasserts reset, enables runtime PM, adds the gadget UDC, exposes the `role` sysfs file, and creates debugfs state.

When a gadget driver starts, `renesas_usb3_start()` validates the driver, initializes the optional PHY, resumes runtime PM, performs RZ/V2M peripheral reset sequencing when needed, and initializes the controller. Initialization configures AXI/EPC registers, enables OTG ID interrupts, checks ID/VBUS, and either connects or disconnects. IRQ handling splits AXI DMA and EPC events: EPC interrupt group 1 handles link, reset, suspend/resume, VBUS, warm/hot reset, and speed changes; interrupt group 2 dispatches EP0 and pipe events.

EP0 setup is decoded in `usb3_irq_epc_pipe0_setup()`. Standard requests such as SET_ADDRESS, GET_STATUS, CLEAR_FEATURE, SET_FEATURE, SET_SEL, SET_ISOCH_DELAY, and SET_CONFIGURATION are handled locally where possible, otherwise delegated to the gadget driver's `setup()` callback. Non-control endpoints use `usb3_start_pipen()` to select a pipe, start DMA when possible, or use register FIFO PIO and enable buffer-ready/last-transfer interrupts.

## Dependencies
Depends on the USB gadget core, USB role switch framework, extcon, debugfs, runtime PM, reset controls, optional PHY, DMA coherent allocation and request mapping, platform device resources, and OF match data. The RZ/V2M path depends on `rzv2m_usb3drd_reset()` and the parent `struct rzv2m_usb3drd` state from `<linux/usb/rzv2m_usb3drd.h>`.

## Integration Points
Registers as platform driver `renesas_usb3` for compatibles including `renesas,r8a7795-usb3-peri`, `renesas,r8a77990-usb3-peri`, `renesas,r8a774c0-usb3-peri`, `renesas,rzv2m-usb3-peri`, and `renesas,rcar-gen3-usb3-peri`. It registers a UDC named `renesas_usb3`, an extcon device advertising USB and USB_HOST cable states, optional role switch userspace control, a `role` sysfs attribute, and a debugfs `b_device` control. On dual-role systems it attaches/releases the companion host device and toggles DRD mode/VBUS bits.

## Risks
Role changes cross several subsystems and can sleep through host `device_attach()`/`device_release_driver()`, so mode transitions depend on correct workqueue and runtime PM sequencing. RZ/V2M has a different DRD register layout and requires parent DRD reset coordination. DMA requires valid PRD allocation, supported maxpacket sizes, request DMA mapping, and careful stop/update ordering. Endpoint RAM mapping is derived from SoC private data; incorrect RAM sizes can expose unusable pipes. Some paths ignore VBUS through a workaround flag, which can hide board-level signal problems.

## Test/Build Signals
Build with the Renesas USB3 peripheral driver, USB gadget core, role-switch/extcon support, and RZ/V2M DRD support when using the `rzv2m` compatible. Runtime signals include `probed with phy` or `probed`, presence of the `renesas_usb3` UDC, successful SuperSpeed/High-Speed enumeration, working `role` sysfs transitions, extcon USB/USB_HOST state updates, debugfs `b_device` behavior, clean suspend/resume, and large endpoint transfers through both DMA-enabled and `use_dma=0` PIO paths.

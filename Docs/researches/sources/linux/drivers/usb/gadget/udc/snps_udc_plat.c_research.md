# Research: sources/linux/drivers/usb/gadget/udc/snps_udc_plat.c

## Purpose
This file is the platform-device wrapper for the Synopsys UDC core. It allocates and populates `struct udc`, maps controller register windows, powers the PHY, wires IRQ and optional extcon notifications, delegates core registration to `udc_probe()`, and performs platform suspend/resume and remove cleanup.

## Important APIs and Data Structures
The central platform callbacks are `udc_plat_probe()`, `udc_plat_remove()`, `udc_plat_suspend()`, and `udc_plat_resume()`. `start_udc()` and `stop_udc()` are local helpers for device-role attach/detach transitions. `udc_drd_work()` and `usbd_connect_notify()` bridge extcon cable state into delayed work.

The file uses `struct platform_device`, `struct resource`, `struct device`, `struct phy`, `struct extcon_dev`, `struct notifier_block`, delayed work embedded in `struct udc`, and the register pointer fields in `struct udc`: `csr`, `regs`, `ep_regs`, `rxfifo`, and `txfifo`.

## Control Flow
Probe allocates `struct udc` with device-managed memory, initializes its spinlock and device pointer, maps the first MMIO resource, derives register subregions from fixed offsets, records the physical base, parses the first DT IRQ, obtains and powers the PHY, and optionally registers an extcon notifier. If extcon state already reports USB device presence, `conn_type` is initialized so delayed work can connect the device.

When `use_dma` is enabled, probe calls `init_dma_pools()` from the core. It then requests a shared IRQ using `udc_irq()`, stores driver data, sets `chiprev` to `UDC_BCM_REV`, and calls `udc_probe()` to register the gadget controller. Failure paths unwind DMA pools, extcon notifier, and PHY power/init state.

Extcon notifications set `udc->conn_type` and schedule `udc_drd_work()`. The work function calls `start_udc()` for device role and `stop_udc()` for idle. `start_udc()` enables setup interrupts, performs basic core initialization, and marks the controller connected only if a gadget driver is bound. `stop_udc()` flushes RX FIFO, masks interrupts, calls the gadget driver's disconnect callback outside the spinlock, empties all endpoint request queues, and marks the device disconnected.

Remove deletes the gadget UDC, refuses to continue if a gadget driver is still registered, frees DMA pools, calls `udc_remove()`, clears platform driver data, powers down/exits the PHY, and unregisters extcon. Suspend stops the UDC and powers down the PHY; resume reinitializes/powers the PHY and restarts the UDC if extcon still reports USB device presence.

## Dependencies
Visible dependencies include platform device APIs, devicetree address and IRQ helpers, PHY APIs, extcon APIs, DMA pool support, interrupt APIs, module registration, and the local `amd5536udc.h` interface. It depends on core functions exported by `snps_udc_core.c`, including `udc_irq()`, `udc_probe()`, `udc_remove()`, `udc_basic_init()`, `udc_mask_unused_interrupts()`, `udc_enable_dev_setup_interrupts()`, `empty_req_queue()`, `init_dma_pools()`, and `free_dma_pools()`.

## Integration Points
This wrapper binds OF compatibles `brcm,ns2-udc`, `brcm,cygnus-udc`, and `brcm,iproc-udc` through `module_platform_driver()`. It is the concrete platform integration for the shared Synopsys core: it supplies MMIO layout, IRQ registration, Broadcom chip revision selection, PHY lifetime, optional extcon/DRD behavior, and PM callbacks.

## Risks
Extcon handling is optional in probe, but remove and PM paths call `extcon_unregister_notifier()` and `extcon_get_state()` through `udc->edev` without a local guard, so non-extcon configurations depend on external assumptions about when these callbacks run. The probe path returns `-EPROBE_DEFER` from extcon lookup before unwinding a PHY that was already initialized and powered, which is a lifetime risk visible from the local control flow.

`stop_udc()` manipulates hardware and calls gadget disconnect while coordinating with the core spinlock; it assumes the core request queues and endpoint state are initialized. Remove calls `free_dma_pools()` unconditionally, while probe only initializes DMA pools when `use_dma` is true, so correctness depends on platform configuration and core globals. The suspend path calls `stop_udc()` before checking extcon state and may call it again if extcon reports connected.

## Test/Build Signals
Build signals include successful platform-driver compilation with OF, PHY, extcon, interrupt, and core UDC symbols available. Runtime signals include successful probe log `Synopsys UDC platform driver probe successful`, IRQ registration under `"snps-udc"`, correct extcon-triggered `idle -> device` and `device -> idle` transitions, working PHY power cycling across suspend/resume, and clean remove log `Synopsys UDC platform driver removed`.

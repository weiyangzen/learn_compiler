# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_core.c

## Purpose
This file implements the BDC platform driver, controller lifecycle operations, memory allocation, PHY/clock setup, scratchpad and status-report-ring setup, suspend/resume, and device-tree binding.

## Important APIs and Data Structures
Externally visible driver functions are `bdc_stop()`, `bdc_reset()`, `bdc_run()`, `bdc_softconn()`, `bdc_softdisconn()`, and `bdc_reinit()`. Internal setup uses `scratchpad_setup()`, `setup_srr()`, `bdc_mem_init()`, `bdc_mem_alloc()`, `bdc_hw_init()`, `bdc_phy_init()`, and `bdc_probe()`. State is held in `struct bdc`, especially `regs`, `scratchpad`, `srr`, `bd_table_pool`, `bdc_ep_array`, `phys`, `clk`, and status handler arrays.

## Control Flow
`bdc_probe()` allocates `struct bdc`, maps registers, gets IRQ and optional PHYs/clock, enables clock and PHYs, sets DMA mask based on capability, initializes hardware, and registers the UDC through `bdc_udc_init()`. Hardware init resets the controller, allocates DMA pools/scratchpad/SRR/endpoint array, initializes registers, and installs status-report handlers. Remove reverses UDC, hardware, PHY, and clock setup.

Controller operations write `BDC_BDCSC` command operation bits and poll operation-in-progress status. Reinit stops and resets the controller, refreshes hardware state with `bdc_mem_init(..., true)`, and reruns the controller. Suspend stops and disables the clock; resume re-enables the clock and reinitializes hardware.

## Dependencies
This file uses platform-device APIs, OF matching, PHY framework, clock framework, DMA mask setup, DMA coherent allocation, DMA pools, MMIO polling, spinlocks, and USB gadget headers. It depends on endpoint and UDC APIs declared in `bdc.h`.

## Integration Points
Device tree compatibles are `brcm,bdc-udc-v2` and `brcm,bdc`. `bdc_udc_init()` registers the gadget interface after core hardware setup. `bdc_mem_init()` installs callbacks implemented in `bdc_ep.c` and `bdc_udc.c`, tying SRR event dispatch to endpoint and upstream-port handlers.

## Risks
Hardware operation polling uses short microsecond timeouts, so slow or misclocked hardware can fail probe/resume. Scratchpad allocation is conditional but later reinit zeroes scratchpad memory when reinit is true, so capability interpretation must be correct. Endpoint count comes from hardware capability registers and drives endpoint array allocation. Error paths must unwind PHYs and clocks in the right order.

## Test and Build Signals
Build requires platform, PHY, clock, DMA pool, and gadget support. Runtime signals include successful bind to compatible nodes, logs for PHY count and DMA width, absence of reset/run timeout errors, and successful `usb_add_gadget_udc()` through `bdc_udc_init()`.

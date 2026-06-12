# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.c

## Purpose
This is the Sun6i ISP platform driver core. It manages DMA parameter tables, global ISP state synchronization, media/V4L2 device registration, interrupts, runtime PM, resources, probe/remove ordering, variant data, and OF matching.

## Important APIs/Data Structures
Public helpers include `sun6i_isp_load_read()`, `sun6i_isp_load_write()`, `sun6i_isp_state_update()`, and `sun6i_isp_tables_configure()`. Important structures are `struct sun6i_isp_device`, `struct sun6i_isp_tables`, `struct sun6i_isp_table`, and `struct sun6i_isp_variant`.

## Control Flow
Probe gets variant data, allocates device state, initializes resources, allocates coherent load/save/LUT/DRC/stats tables, registers media and V4L2 devices, then sets up proc, capture, and params entities. Interrupt handling reads status/enables, processes frame finish before parameter-load, advances capture completion, completes parameter/capture state updates, writes PARA_READY for new load-buffer state, and clears interrupt status. Runtime PM toggles reset and module/RAM clocks.

## Dependencies
It depends on platform/OF, clocks, DMA coherent allocation, interrupts, runtime PM, regmap MMIO, resets, V4L2 device/media-controller APIs, and local capture/params/proc modules.

## Integration Points
This file is the hub for all Sun6i ISP subcomponents. `sun6i_isp_proc.c` starts streaming and calls table/configuration helpers; capture and params state machines plug into `sun6i_isp_state_update()`.

## Risks
The table setup error path returns early without freeing already allocated earlier tables, which is a cleanup risk on partial allocation failure. Interrupt ordering is important because finish and parameter-load can arrive in one ISR. `sun6i_isp_address_value()` is declared in the header but not defined in this listed file set; address macros are otherwise used through `SUN6I_ISP_ADDR_VALUE`.

## Test/Build Signals
Build requires all subcomponent objects linked. Runtime signals include successful probe for `allwinner,sun8i-v3s-isp`, media device registration, IRQ handling on frame finish/PARA_LOAD, and runtime PM resume during streaming.

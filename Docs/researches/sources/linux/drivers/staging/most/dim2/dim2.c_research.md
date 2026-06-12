# Research: sources/linux/drivers/staging/most/dim2/dim2.c

## Purpose
This file implements the Linux platform driver and MOST hardware-dependent module for DIM2/MediaLB hardware. It connects MOST core channels and MBO buffers to the DIM2 HAL, handles interrupts, DMA allocation, network status messages, sysfs state, and platform-specific clock/PHY setup.

## Important APIs and Data Structures
`struct hdm_channel` tracks per-channel initialization, HAL channel state, DBR reset behavior, pending/started MBO lists, direction, and data type. `struct dim2_hdm` owns the device, 31 DMA channels, MOST interface, channel capabilities, MMIO base, clocks, network-info thread state, MAC/link state, and platform disable hook. MOST callbacks include `configure_channel()`, `enqueue()`, `poison_channel()`, `request_netinfo()`, `dma_alloc()`, and `dma_free()`. IRQ handlers service MLB and AHB interrupts through the HAL.

## Control Flow
Probe allocates the device, parses `microchip,clock-speed`, maps registers, runs platform enable hooks, starts the HAL via `dim_startup()`, requests AHB and MLB IRQs, starts the network-info thread, initializes channel capabilities, fills `struct most_interface`, and registers it with MOST core. Channel configuration normalizes buffer sizes, initializes the appropriate HAL channel type, and records channel state. Enqueue adds MBOs to a pending list and starts transfer if the HAL reports readiness and DBR space. Interrupt task handling services completed buffers, moves or completes MBOs, and attempts new transfers. Remove deregisters the MOST interface.

## Dependencies
The file depends on platform devices, OF matching, MMIO, IRQs, clocks, DMA coherent allocation, kthreads, MOST core APIs, and local `hal.h`, `errors.h`, and `sysfs.h`.

## Integration Points
It is linked with `hal.c` in `most_dim2.o`; all direct hardware protocol operations go through HAL functions. MOST core calls the interface callbacks and supplies/receives MBOs. Device-tree compatibles select platform setup for i.MX6, Renesas Gen2/Gen3 MLP, or Xilinx OS62420 variants.

## Risks
Global `dim_lock` serializes HAL and list access, so long operations under it can affect IRQ latency. MBO lifecycle spans pending and started lists, making poison/remove paths sensitive to completion ordering. Platform enable functions write board-specific registers near the DIM2 block and depend on accurate clock-speed parsing. The network-info parser recognizes a fixed packet signature.

## Test and Build Signals
Build signals require MOST core, OF, IOMEM, DMA, and local HAL symbols. Runtime signals include successful `hdm_dim2` probe, `state` sysfs showing lock when MediaLB locks, IRQs firing and completing MBOs, MOST channels configuring for control/async/isoc/sync data types, coherent DMA buffers allocated, and clean deregistration without stranded MBOs.

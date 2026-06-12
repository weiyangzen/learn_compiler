# Research: sources/linux/drivers/media/pci/cobalt/cobalt-driver.h

## Purpose
Defines the central Cobalt hardware constants, register address macros, debug/logging macros, stream/card structures, and inline MMIO/CPU-bus helpers shared by the Cobalt driver files.

## Important APIs/Data Structures
Major structures are `struct cobalt`, `struct cobalt_stream`, `struct cobalt_buffer`, `struct cobalt_i2c_data`, `struct pci_consistent_buffer`, and `struct sg_dma_desc_info`. It defines stream counts, node indices, audio stream indices, sysstat/sysctrl bits, BAR offsets, video module address macros, bytes-per-pixel constants, and inline helpers such as `cobalt_read_bar1`, `cobalt_s_bit_sysctrl`, and `cobalt_bus_read32`.

## Control Flow
The header itself has inline control in MMIO helpers. `cobalt_s_bit_sysctrl` serializes read/modify/write of the system control register with `pci_lock`. CPU-bus helpers write the bus address register and then access lower/upper data windows.

## Dependencies
Depends on Linux PCI, spinlock, I2C, list, workqueue, mutex, V4L2, and videobuf2 DMA-SG APIs. It includes all Cobalt FPGA register-map headers.

## Integration Points
Every Cobalt implementation file uses this header to access the card object, stream state, sysctrl/sysstat bits, register maps, and logging. It also exposes `cobalt_pcie_status_show` implemented in `cobalt-driver.c`.

## Risks
Because this header centralizes hardware layout, incorrect offsets or bit definitions affect all Cobalt subsystems. `COBALT_NUM_STREAMS` is 12 but DMA-related constants allow up to 16 channels, so stream/channel mapping changes must preserve bounds. The inline bus write helper named `cobalt_bus_write32` accepts a `u16 data` argument, which is surprising for a 32-bit-named function.

## Test/Build Signals
Build signals include successful compilation of all Cobalt objects. Runtime signals include correct stream-to-DMA mapping logs, sysctrl bit operations, and valid MMIO access during PCI setup, streaming, and diagnostics.

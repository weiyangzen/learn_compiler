# Research: sources/linux/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.h

## Purpose
`intel-thc-dev.h` is the public device-level contract for the Intel Touch Host Controller hardware layer. It defines the THC device state container, port and interrupt enums, register map offsets, and exported functions used by Intel THC transport code.

## Important APIs/Data Structures
`enum thc_port_type` distinguishes SPI-backed HIDSPI and I2C-backed HIDI2C operation. `enum thc_int_type` defines bit positions for interrupt classes returned by `thc_interrupt_handler()`: non-DMA, RXDMA1, RXDMA2, SWDMA, TXDMA, PIO completion, I2C sub-IP, transaction error, fatal error, and unknown.

`struct thc_device` is the central state object. It carries the Linux `struct device`, regmap, MMIO base, bus mutex, selected port, PIO interrupt support flag, `struct thc_dma_context`, wake-on-touch state, wait queues and completion flags for TX/SWDMA, performance delay, saved I2C sub-IP registers, and I2C Rx max-size/delay configuration state.

## Control Flow
Consumers first call `thc_dev_init()` to allocate and initialize the device context. They then select a port with `thc_port_select()`, configure SPI or I2C parameters, configure interrupts, and optionally configure DMA via declarations from `intel-thc-dma.h`. PIO APIs provide direct touch device access, while interrupt APIs expose both setup and runtime cause classification. I2C-specific functions configure sub-IP registers and preserve them across low-power transitions.

## Dependencies
This header includes Linux character-device, mutex, and workqueue headers, plus `intel-thc-dma.h` and `intel-thc-wot.h`. The implementation depends on bit definitions in `intel-thc-hw.h`, but those are intentionally not included here.

## Integration Points
The exported declarations are module-namespace APIs for Intel THC client drivers. `struct thc_device` embeds both DMA and wake-on-touch state, making this header the junction between hardware register access, DMA data movement, ACPI wake GPIO setup, and HID transport logic.

## Risks
Because this header exposes the full mutable `struct thc_device`, callers can potentially alter fields that are intended to be maintained by helper APIs. Feature-enable functions rely on state fields such as `i2c_max_rx_size` and `i2c_int_delay_us`, so direct mutation can desynchronize hardware and software state. The interrupt enum is used as bit indices, so reordering would be ABI-like within the driver stack.

## Test/Build Signals
Compile signals include successful inclusion from all Intel THC implementation and transport files without circular declarations. Runtime validation should confirm that exported interrupt bits match the caller's handling logic and that the lifetime of `dma_ctx`, `wot`, and `i2c_subip_regs` matches device initialization and teardown paths.

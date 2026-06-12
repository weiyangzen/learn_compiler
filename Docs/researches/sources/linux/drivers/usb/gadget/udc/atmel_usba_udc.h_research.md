# Research: sources/linux/drivers/usb/gadget/udc/atmel_usba_udc.h

## Purpose

This header defines the register map, bitfield helpers, endpoint/DMA constants, debug macros, control-state enumeration, and core data structures for the Atmel USBA high-speed UDC driver.

## Important APIs and Data Structures

- Register offsets cover controller registers, endpoint registers, and DMA channel registers.
- Bitfield definitions cover controller address/enable/detach/wakeup state, frame number, interrupt groups, endpoint reset, USB test mode, endpoint configuration, endpoint control and status, FIFO byte counts, short-packet state, and DMA control/status.
- `USBA_BF()`, `USBA_BFEXT()`, and `USBA_BFINS()` build, extract, and insert bitfields.
- Register access macros `usba_readl()`, `usba_writel()`, `usba_ep_readl()`, `usba_ep_writel()`, `usba_dma_readl()`, and `usba_dma_writel()` centralize MMIO offsets.
- Address macros `USBA_EPT_BASE()`, `USBA_DMA_BASE()`, and `USBA_FIFO_BASE()` compute per-endpoint register and FIFO bases.
- `enum usba_ctrl_state` enumerates EP0 stages, including setup wait, data in/out, status in/out, address status, and test status.
- `struct usba_dma_desc`, `struct usba_fifo_cfg`, `struct usba_ep`, `struct usba_ep_config`, `struct usba_request`, `struct usba_udc_errata`, `struct usba_udc_config`, and `struct usba_udc` define the driver's persistent state.

## Control Flow

The header establishes how `atmel_usba_udc.c` programs hardware. Endpoint configuration uses `USBA_BF(EPT_SIZE, ...)`, `USBA_BF(EPT_TYPE, ...)`, `USBA_BF(BK_NUMBER, ...)`, and direction bits before enabling endpoints. Interrupt dispatch extracts endpoint and DMA interrupt bitmaps from `INT_STA` using `USBA_BFEXT()`. EP0 control flow uses `enum usba_ctrl_state` to interpret TX complete, RX ready, and setup events. DMA completion computes residual length from `DMA_STATUS` fields.

## Dependencies

The header depends on Linux GPIO descriptors and assumes the C file includes kernel USB, DMA, platform, clock, debugfs, and MMIO headers as needed. Its structures embed `struct usb_ep`, `struct usb_request`, `struct usb_gadget`, `struct usb_gadget_driver`, `struct platform_device`, `struct clk`, and optional debugfs entries.

## Integration Points

`struct usba_ep` bridges each hardware endpoint to a Linux gadget endpoint and stores endpoint MMIO, DMA MMIO, FIFO address, capabilities, FIFO sizing, queue state, and control-state data. `struct usba_udc` bridges platform resources to the gadget framework and tracks clocks, VBUS, errata, endpoint array, interrupt enable cache, device status, and PM state. `struct usba_udc_config` and `struct usba_ep_config` are consumed by device tree match data to describe SoC-specific endpoint capability sets.

## Risks

Register bitfields are hardware ABI and many are reused across set, clear, enable, disable, and status registers with different semantics. Incorrect bitfield sizes or offsets can break endpoint mapping, DMA completion, or bus-state interrupts. `USBA_NR_DMAS` fixes dispatch assumptions for DMA-capable endpoints. `struct usba_ep` stores endpoint names in an 8-byte array, so endpoint naming conventions must remain short. The EP0 state enum must remain synchronized with `usba_control_irq()` behavior in the C file.

## Test and Build Signals

Build signals include `atmel_usba_udc.c` compiling against all register helpers and structure fields with both debugfs configurations. Runtime signals include correct endpoint register addressing, correct FIFO and DMA channel selection per endpoint, successful extraction of frame number and interrupt bitmaps, stable EP0 state transitions, and expected DMA residual accounting during transfer completion and dequeue.

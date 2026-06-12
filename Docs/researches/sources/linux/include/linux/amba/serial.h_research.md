# Research: sources/linux/include/linux/amba/serial.h

## Purpose
This header centralizes register offsets, bit definitions, and small platform-data hooks for ARM AMBA PL010/PL011 UART variants, including vendor-specific ST and ZTE layouts. It is shared by serial drivers and low-level code that need stable symbolic names for UART registers.

## Important APIs and Data Structures
The file defines UART register offsets such as `UART01x_DR`, `UART01x_FR`, `UART011_IBRD`, `UART011_LCRH`, interrupt registers, DMA control registers, and vendor-specific ST/ZTE offsets. Bit macros cover data errors, flag status, control bits, line control fields, FIFO thresholds, interrupt masks/status/clear bits, and DMA enable bits. `struct amba_pl010_data` exposes a `set_mctrl()` callback for modem-control updates. `struct amba_pl011_data` carries DMA filter parameters, polling controls, and optional `init()`/`exit()` hooks.

## Control Flow
The header itself has no executable flow. Runtime code uses the offsets to read/write MMIO registers, composes threshold fields with `FIELD_PREP_CONST`, and dispatches platform callbacks when UART setup or teardown needs board-specific work. The `__ASSEMBLY__` guard keeps C-only declarations and bitfield helpers out of assembly users.

## Dependencies
It depends on `linux/types.h` universally and on `linux/bitfield.h` plus `linux/bits.h` for C builds. It forward declares `struct amba_device` and `struct dma_chan`, avoiding heavier bus and dmaengine includes for decompressor or low-level users.

## Integration Points
The constants integrate with AMBA serial drivers, early console code, and platform data providers. DMA fields in `amba_pl011_data` connect the UART driver to dmaengine channel filtering and RX polling policy. Vendor-specific offsets let a common driver support ARM, ST, and ZTE register maps.

## Risks
Several variants reuse the same offset for different semantics, so code must select the right register map before using a macro. Some macros use plain shifts because assembly code consumes them, while others use `BIT()` and `GENMASK()`, so users must respect the C versus assembly boundary. Incorrect FIFO threshold or DMA watermark values can cause interrupt storms, RX overruns, or stalled DMA.

## Test and Build Signals
Build signals include serial driver compilation in both C and assembly-including contexts. Runtime signals include working console I/O, correct interrupt masking/clearing, DMA RX/TX operation, and vendor UART variants reporting expected busy, FIFO, and modem-control states.

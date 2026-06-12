# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn66xx_regs.h

## Purpose
This header defines the CN6XXX/CN66XX LiquidIO register map and bit masks for PCIe config, SLI windows, IQ/OQ queues, packet control, interrupts, BAR1 index registers, DPI, reset, and miscellaneous hardware resources.

## Important APIs/Data Structures
- PCIe config macros cover MSI, PCIe capability/control, link, slot, enhanced capability, error status/masks, and filter mask offsets.
- SLI macros define window read/write registers, scratch registers, IQ/OQ base/size/doorbell/counter/credit registers, packet-control registers, interrupt enable/status registers, and queue reset indicators.
- BAR1 macros compute per-index, per-port BAR1 mapping registers.
- Interrupt masks group packet-data, DMA-force, pipe/error, and PCIe-related interrupt sources.
- DPI and reset macros support DMA engine configuration and soft reset/boot clock reads.

## Control Flow
There is no executable control flow. This header is a macro-only hardware contract.

## Dependencies
- Assumes kernel bit helpers and fixed-width integer types from including files.
- Consumed through LiquidIO MMIO/PCI CSR read and write helpers.

## Integration Points
- `cn66xx_device.c` uses these macros for reset, queue setup, PCIe tuning, interrupt handling, BAR1 setup, and register-address setup.
- `cn68xx_device.c` reuses many CN6XXX register definitions and adds CN68XX-specific definitions from `cn68xx_regs.h`.

## Risks
- CN66XX and CN68XX share many definitions but not all behavior; using a shared macro for a chip-specific semantic can misconfigure hardware.
- Interrupt masks directly affect which conditions are reported to LiquidIO core, so grouped masks must remain conservative.
- Queue and BAR1 address macros encode port/index shifts that must match the hardware manual.

## Test/Build Signals
- Compile-time validation occurs through CN66XX and CN68XX device files.
- Runtime validation includes successful soft reset, BAR1 memory access, IQ/OQ packet traffic, interrupt delivery, and PCIe error reporting on CN6XXX hardware.

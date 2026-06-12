# Research: sources/linux/drivers/spi/spi-rockchip-sfc.c

## Purpose

This file implements the Rockchip Serial Flash Controller as a `spi-mem` host for SPI NOR-like memory operations. It is specialized for command/address/dummy/data transactions rather than generic full-duplex SPI messages. The controller supports up to two chip selects, dual/quad data bus widths, runtime PM, and an optional controller DMA path for larger aligned transfers.

## Important APIs and Data Structures

- `struct rockchip_sfc` owns the device, MMIO base, clocks, per-CS speed cache, DMA bounce buffer, completion, controller pointer, version, and maximum I/O size.
- `rockchip_sfc_mem_ops` exposes `.exec_op` and `.adjust_op_size` to the SPI memory layer.
- `rockchip_sfc_mem_caps` advertises per-operation frequency support.
- Register definitions cover controller setup, interrupt masking/clearing, FIFO status, transfer command/address/data registers, DMA trigger/address, and version-dependent length extension registers.

## Control Flow

Probe allocates a SPI host, maps registers, gets `clk_sfc` and `hclk_sfc` unless ACPI supplies a clock frequency, requests the IRQ, initializes the controller, configures runtime PM, optionally allocates and maps a DMA bounce buffer, then registers the controller.

For each memory op, `rockchip_sfc_exec_mem_op()` runtime-resumes the device, updates the clock if `op->max_freq` changed, rewrites unsupported dummy-after-command forms into address cycles, programs command/address/dummy/data fields, and transfers data either through FIFO polling or through the DMA trigger path. It finishes by polling for idle and autosuspending.

## Dependencies

The driver depends on the SPI memory framework, platform-device probing, MMIO accessors, clocks, interrupts, completions, DMA mapping, runtime/system PM, pinctrl sleep/default states, OF properties, and ACPI companion checks. It uses `readl_poll_timeout()` for reset, FIFO readiness, and idle checks.

## Integration Points

The SPI core sees a half-duplex controller with `SPI_TX_DUAL`, `SPI_TX_QUAD`, `SPI_RX_DUAL`, and `SPI_RX_QUAD` mode bits. Device tree matching is via `"rockchip,sfc"`. The optional `"rockchip,sfc-no-dma"` property disables the bounce-buffer DMA path. Suspend/resume routes through runtime PM and reinitializes controller registers after resume.

## Risks

The DMA address is written as a 32-bit value, so the allocated buffer must remain DMA32-addressable. `rockchip_sfc_adjust_op_work()` casts away `const` on the memory op to mutate dummy/address fields, which is intentional here but easy to misuse. Remove and error paths unmap/free DMA resources even when DMA was disabled, relying on zero or null state to be harmless. Version handling is limited: `rockchip_sfc_get_max_iosize()` currently always returns the v3 size despite newer constants.

## Test and Build Signals

The file is self-contained as a platform driver through `module_platform_driver(rockchip_sfc_driver)`. Probe-time failures are reported for missing clocks, IRQ request failure, DMA allocation/mapping failure, and controller registration failure. Runtime error signals include reset timeout, FIFO readiness timeout, DMA completion timeout, transfer length mismatch, and final idle timeout.

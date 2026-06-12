# Research: sources/linux/drivers/i2c/busses/i2c-mt65xx.c

## Purpose
This file implements the MediaTek MT65xx-family I2C bus driver for many SoCs. It handles SoC-specific register layouts and timing capabilities, DMA-backed transfers, repeated-start and write-then-read optimizations, PMIC-side buses, runtime clock/regulator control, and noirq suspend/resume.

## Important APIs/Data Structures
- `struct mtk_i2c` is the per-controller state: adapter, device, MMIO bases for I2C and DMA, completion, clock bulk array, timing registers, AC timing data, firmware timing data, speed/source-divider settings, IRQ status, PMIC/push-pull flags, operation mode, auto-restart state, and compatible data.
- `struct mtk_i2c_compatible` describes each SoC's register table, quirks, timing-adjust support, DMA behavior, PMIC support, auto-restart behavior, and DMA address width.
- `struct mtk_i2c_ac_timing` and `struct i2c_spec_values` represent timing calculations against I2C standard, fast, and fast-plus constraints.
- `mt_i2c_regs_v1`, `_v2`, and `_v3` map logical register offsets to SoC-specific offsets.
- Adapter quirks limit zero-length and maximum transfer sizes for selected SoCs.

## Control Flow
Probe maps controller and DMA MMIO resources, gets the IRQ, initializes the completion, selects compatible data, configures adapter fields and optional bus regulator, parses firmware `clock-frequency`, `clock-div`, PMIC, push-pull, and timing properties, acquires required and optional clocks, calculates timing registers from the selected parent clock, sets DMA mask when needed, briefly enables clocks to initialize hardware, requests the IRQ, and registers the adapter.

`mtk_i2c_transfer()` enables the optional bus regulator and all clocks for each transfer, chooses auto-restart mode, optionally collapses a two-message same-address write-then-read sequence into hardware `WRRD` mode, and loops through messages. Each low-level transfer clears and enables interrupts, programs control bits, address, transfer lengths, transaction count, DMA direction/configuration, DMA-safe buffers and DMA addresses, starts DMA and the I2C transaction, then waits for completion. Cleanup unmaps DMA buffers, disables interrupts, checks timeout and ACK error status, and reinitializes hardware on faults.

The IRQ handler reads and clears interrupt status, accumulates ACK/error/completion bits, handles the high-speed auto-restart special case by issuing the next start, and completes the waiting transfer when transaction completion or restart status is observed. Timing setup searches sample-count, step-count, and clock-divider combinations that meet the I2C timing spec and writes either legacy timing registers or adjusted AC timing registers depending on SoC capability.

## Dependencies
- Linux platform, OF, IRQ, completion, clk bulk, regulator, DMA mapping, I2C core, PM sleep, and firmware timing APIs.
- Device tree compatibles for MT2712, MT6577, MT6589, MT7622, MT7981, MT7986, MT8168, MT8173, MT8183, MT8186, MT8188, and MT8192 variants.
- A paired APDMA hardware block mapped as resource 1.
- Firmware properties `clock-frequency`, `clock-div`, `mediatek,have-pmic`, `mediatek,use-push-pull`, and generic I2C timing properties.

## Integration Points
- Registers a normal Linux I2C adapter with SoC-specific quirks and optional `vbus` regulator.
- Uses the I2C core DMA-safe buffer helpers for caller buffers.
- NOIRQ PM callbacks mark the adapter suspended/resumed and prepare/unprepare clocks around hardware reinitialization.
- PMIC buses use a separate PMIC clock and path-direction register setup when compatible data allows it.

## Risks
- The driver always uses DMA, so DMA mapping, DMA address-width setup, and APDMA reset behavior are central to correctness.
- Timing calculation failure leaves default-initialized timing fields; unsupported firmware speed or divider combinations can prevent reliable bus operation.
- Auto-restart and high-speed master-code handling require careful interrupt filtering through `ignore_restart_irq`.
- Combined write-then-read optimization changes message stepping and must stay aligned with transfer length programming.
- Error paths reinitialize hardware on timeout and ACK errors but rely on proper DMA unmap and buffer release for all operation modes.
- Adapter functionality drops SMBus Quick only when quirks report no zero-length support.

## Test/Build Signals
- Builds as GPL v2 platform driver `i2c-mt65xx`.
- Probe errors cover missing resources, clocks, invalid DT clock divider, PMIC mismatch, DMA mask setup, clock enable, IRQ request, and adapter registration.
- Runtime debug signals include transfer timeout register dumps, ACK errors, DMA warm reset timeout, and unsupported speed messages.
- Test coverage should include standard/fast/fast-plus/high-speed timing, single read/write, combined WRRD, multi-message auto-restart, PMIC path, optional regulator, suspend/resume, and SoC-specific quirk limits.

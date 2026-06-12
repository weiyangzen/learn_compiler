# Research: sources/linux/drivers/mmc/host/meson-gx-mmc.c

## Purpose
This file implements the Amlogic Meson GX/AXG SD/eMMC host driver. It manages the SD_EMMC controller clock tree, request descriptors, bounce-buffer or descriptor-chain DMA transfers, IRQ-driven command sequencing, tuning/resampling, power and voltage switching, SDIO IRQs, and variant differences between GX and AXG register layouts.

## Important APIs/Data Structures
- `struct meson_mmc_data` carries variant-specific clock delay masks, always-on bit, adjustment register offset, and SDIO sleep IRQ bit.
- `struct sd_emmc_desc` is the hardware command/data descriptor used for descriptor-chain mode.
- `struct meson_host` stores device/MMC state, active command, MMIO registers, derived clocks, DDR state, pinctrl clock gate state, bounce buffers, descriptor buffer, IRQ, request pre/post status, and SDIO lock.
- `meson_mmc_ops` exposes request, IOS, card-detect, pre/post request, tuning, card-busy, voltage-switch, and SDIO IRQ hooks.
- Transfer helpers select descriptor-chain DMA when SG alignment allows, otherwise bounce through coherent memory or controller SRAM for the `dram-access-quirk`.

## Control Flow
Probe allocates and initializes the host, reads regulators and DT properties, resets the device, maps registers, gets IRQ and optional card-detect IRQ, obtains pinctrl and clocks, registers a controller-local mux/divider clock, initializes configuration, enables interrupts, allocates bounce and descriptor buffers, and registers the MMC host. Requests determine whether pre-mapping is needed, validate SRAM bounce alignment for the DRAM access quirk, stop any current descriptor, and start SBC or main command. The hard IRQ acknowledges status, handles SDIO IRQs, decodes CRC/timeouts, reads responses, marks bytes transferred, and wakes the thread. The thread stops descriptors on error, copies bounce-buffer reads, advances to the next command or stop command, or completes the request and runs `post_req` if needed. IOS changes power regulators, bus width, resampling state, and clock rate/DDR mode.

## Dependencies
- Linux MMC core, SDIO, slot GPIO, DMA mapping/coherent allocation, clocks/clock providers, reset, regulators, pinctrl, interrupts, platform resources, OF match data, bitfields, and I/O polling.
- Requires two input clocks (`clkin0`, `clkin1`) plus a core clock and optional `clk-gate` pinctrl state.
- Variant-specific behavior is selected by OF compatibles for `meson-gx`, `gxbb`, `gxl`, `gxm`, and `axg`.

## Integration Points
- MMC core uses command queue-like `pre_req`/`post_req` mapping to reduce request latency for descriptor-chain mode.
- SDIO IRQs are disabled in the IRQ handler and re-enabled through the MMC core acknowledge path.
- Regulator integration supports VMMC, VQMMC, and signal-voltage switching.
- The driver registers internal clock framework mux/divider clocks that back `mmc->actual_clock` and tuning calculations.
- The optional `amlogic,dram-access-quirk` property switches the transfer model to controller SRAM instead of DDR-accessible DMA.

## Risks
- Descriptor-chain mode is sensitive to SG offset and block-size alignment, especially for SDIO block mode.
- Clock gating is explicitly risky; when pinctrl gating is unavailable the fallback `CFG_STOP_CLOCK` method is described as unsafe.
- Error handling must stop descriptors before completing requests to prevent late IRQs after `mmc_request_done()`.
- The SRAM bounce path only accepts 32-bit aligned SG offsets and lengths and limits segment count/request size.
- HS400 is forcibly disabled because reliable enablement is unknown.

## Test/Build Signals
- Build coverage needs MMC, SDIO, DMA, clock provider, regulator, reset, pinctrl, and platform/OF support.
- Runtime signals include descriptor-chain versus bounce-buffer selection warnings, tuning success/failure, CRC/timeout IRQs, SDIO IRQ signaling, clock-rate debug output, and validation errors for unaligned SRAM bounce requests.

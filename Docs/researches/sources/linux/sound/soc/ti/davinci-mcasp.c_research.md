# Research: sources/linux/sound/soc/ti/davinci-mcasp.c

## Purpose
This file implements the TI DaVinci/OMAP/Sitara/K3 McASP CPU DAI driver. It supports IIS/TDM audio and DIT S/PDIF transmit mode, configures serializers, clocks, AFIFO, DMA, interrupts, optional GPIO use of pins, and runtime PM context save/restore.

## Important APIs/data structures
`struct davinci_mcasp` is the central runtime object: DMA data, platform data, MMIO base, DAI format, IEC958 status, TDM slots/masks, serializer directions, clock state, FIFO depths, active streams, channel constraints, optional GPIO chip, and PM context. DAI callbacks include startup, shutdown, trigger, delay, `hw_params`, `set_fmt`, `set_clkdiv`, `set_sysclk`, and `set_tdm_slot`. Helper paths configure channel size, common serializer/FIFO setup, IIS mode, DIT mode, and clock divider calculation.

## Control flow
Probe validates platform data or OF, maps MMIO, enables runtime PM, parses configuration, initializes pins as McASP, optionally requests common/RX/TX IRQs, sets DMA addresses from `mpu` or `dat` resources, determines FIFO base by IP version, builds channel-constraint lists, reparents legacy clocks, probes DMA controller type, registers the correct eDMA/SDMA/UDMA PCM platform, registers the DAI matching op mode, and optionally registers a GPIO chip. Startup enforces one stream per direction and installs ALSA constraints. `hw_params()` validates format, reapplies DAI format, calculates implicit BCLK dividers if needed, configures serializers/FIFO, mode-specific TDM or DIT registers, and sample width. Triggers start/stop clock, serializer, state-machine, FIFO, and IRQ bits.

## Dependencies
The file depends on ASoC, dmaengine PCM data, TI eDMA/SDMA/UDMA PCM helpers, platform/OF properties, runtime PM, clocks, GPIO library when enabled, IRQs, bitmap helpers, and register definitions from `davinci-mcasp.h`.

## Integration points
Kconfig `SND_SOC_DAVINCI_MCASP` builds this driver and selects all TI DMA PCM helpers. Machine drivers such as `davinci-evm.c` bind to its OF node. Compatible strings select hardware defaults for DM646x, DA830, AM33xx, DRA7, and OMAP4 McASP variants.

## Risks
The driver is broad and hardware-version-sensitive. Bad DT values for `op-mode`, `tdm-slots`, `serial-dir`, async mode, or FIFO events can prevent audio or constrain it incorrectly. Clock-divider estimation tolerates only 1000 ppm in constraints. Synchronous TX/RX streams share channel and format constraints. GPIO mode is allowed only when audio parameters are missing or pins are inactive.

## Test/build signals
Build should cover all DMA backend combinations and GPIO/PM configs. Runtime signals include insufficient DT parameter errors, IRQ request failures, DMA controller detection errors, PCM registration failures, sample-rate PPM messages, and XRUN warnings from IRQ handlers. Tests should cover IIS playback/capture, async TX/RX, DIT S/PDIF, multiple serializers, AFIFO depths, runtime suspend/resume, and GPIO-only McASP nodes.

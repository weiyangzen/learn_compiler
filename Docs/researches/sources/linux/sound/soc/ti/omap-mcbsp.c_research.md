# Research: sources/linux/sound/soc/ti/omap-mcbsp.c

## Purpose
This is the OMAP McBSP ASoC CPU DAI driver. It controls McBSP serial audio ports, configures I2S/left-justified/DSP modes, manages clocks, DMA addresses, FIFO thresholds, interrupts, runtime PM, latency QoS, and registers an sDMA PCM platform.

## Important APIs/Data Structures
The implementation centers on `struct omap_mcbsp` from `omap-mcbsp-priv.h`. `mcbsp_dai_ops` provides probe/remove, startup/shutdown, prepare, trigger, delay, hw_params, set_fmt, set_clkdiv, and set_sysclk. OF match data supplies platform capabilities for OMAP2420, OMAP2430, OMAP3, and OMAP4. Sysfs attributes expose max TX/RX thresholds and DMA operation mode when FIFO support exists.

## Control Flow
Platform probe selects platform data from DT or legacy pdata, allocates state, initializes MMIO, IRQ, DMA, clocks, FIFO attributes, and sidetone, then registers component/DAI and sDMA. DAI startup reserves the McBSP and requests IRQs when the first stream opens, then applies FIFO-related PCM constraints. Format/sysclk/clkdiv callbacks prepare cached register settings. `hw_params` selects word length, packet threshold, latency, frame layout, frame period, and writes the register config unless another stream already configured the port. Trigger increments/decrements active count and starts/stops transmitter/receiver, SRG, frame sync, CCR release/reset, and sidetone.

## Dependencies
The file depends on ASoC DAI/component APIs, DMAengine PCM, runtime PM, PM QoS, OF/platform data, `omap-mcbsp-priv.h`, public `omap-mcbsp.h`, and `sdma-pcm.h`.

## Integration Points
Machine drivers use the public sysclk and divider IDs from `omap-mcbsp.h`. Board DAI links bind to McBSP components either by fixed names such as `omap-mcbsp.2` or by DT phandles. Sidetone is integrated through `omap_mcbsp_st_init/start/stop`. DMA channel names are `tx` and `rx` for DT.

## Risks
Register state is cached and shared across playback/capture, so ordering of set_fmt, set_sysclk, and hw_params matters. Threshold mode can reject period sizes that cannot be divided into a valid packet size. Active clock changes are rejected unless the frequency is unchanged. Probe mutates the global DAI format mask for 16-bit-only instances, which can affect later instances.

## Test/Build Signals
Build succeeds when all McBSP register macros and sDMA helpers resolve. Runtime signals include IRQ error logs for sync/underflow/overflow, sysfs threshold controls for FIFO-equipped ports, PCM constraints on period/buffer sizes, and successful `omap-mcbsp` platform registration for supported compatible strings.

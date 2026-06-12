# Research: sources/linux/sound/soc/codecs/rt721-sdca-sdw.c

## Purpose
This file is the SoundWire bus driver for the RT721 SDCA codec. It defines byte and MBQ regmaps, SoundWire port capabilities, SDCA interrupt handling, status-driven hardware initialization, runtime/system PM behavior, and module binding for RT721.

## Important APIs/Data Structures
The file defines `rt721_sdca_regmap` for 8-bit SDCA/SoundWire-accessible registers and `rt721_sdca_mbq_regmap` for 16-bit MBQ/vendor registers. Register filters are split into normal and MBQ readable/volatile callbacks. `rt721_sdca_slave_ops` wires `read_prop`, `interrupt_callback`, and `update_status` into SoundWire. The device table matches Realtek SDW part 0x721.

The interrupt handler records `scp_sdca_stat1` and `scp_sdca_stat2` in `struct rt721_sdca_priv`, clears SDCA cascade interrupt bits, and schedules jack detection work unless system suspend disabled interrupts.

## Control Flow
Probe creates the MBQ regmap, creates the normal SDCA regmap, and calls `rt721_sdca_init()`. `read_prop` declares source ports 2 and 6, sink ports 1 and 3, full DPN type, simple channel prepare, wake capability, paging, three-lane support, and a 1380-unit clock-stop timeout. On attach, `update_status` restores SDCA interrupt masks when a headset jack exists and calls `rt721_sdca_io_init()` if hardware is not initialized.

The interrupt callback cancels pending jack work, preserves button status if needed, locks `disable_irq_lock`, reads and clears SDCA interrupt status with up to three retry checks, then schedules `jack_detect_work` after 280 ms for SDCA cascade events. System suspend disables SDCA interrupt masks under the same lock before entering cache-only suspend; resume re-enables masks if needed and syncs both regmaps.

## Dependencies
The file depends on SoundWire core/registers, regmap SoundWire helpers, runtime/system PM, module infrastructure, `rt721-sdca.h`, `rt721-sdca-sdw.h`, and shared RT SDW helper declarations included through `rt-sdw-common.h`.

## Integration Points
It is the transport layer for the component implemented in `rt721-sdca.c`. The port properties must match that component's DAI mapping: port 1 headphone playback, port 2 headset capture, port 3 speaker playback, and port 6 DMIC capture. The interrupt path feeds jack/button status into delayed work owned by the codec core.

## Risks
The interrupt clearing loop relies on SoundWire no-PM accesses while coordinating with suspend; lock misuse could lose jack events or schedule work after masks are disabled. Regmap readable/volatile lists must stay synchronized with controls and preset writes in the codec core. Both normal and MBQ caches must be kept coherent across detach/resume, and missing one sync can leave controls stale.

## Test/Build Signals
Build requires SoundWire SDCA, regmap, runtime PM, and ASoC codec support. Runtime checks should verify SDW enumeration for 0x721, correct DPN port capabilities, attach-triggered `rt721_sdca_io_init()`, jack and button interrupts through SDCA_0/SDCA_8, system suspend interrupt masking, and regcache restoration for both regmaps.

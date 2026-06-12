# Research: sources/linux/sound/soc/intel/catpt/core.h

## Purpose
`core.h` is the central private header for the Intel CATPT LPT/WPT AudioDSP driver. It ties together device state, firmware IPC state, SRAM allocation state, DMA helpers, DSP power helpers, firmware boot helpers, and the ASoC platform/stream runtime interfaces used by the CATPT implementation files.

## Important APIs/Data Structures
Key structures are `struct catpt_dev`, `struct catpt_spec`, `struct catpt_ipc`, `struct catpt_ipc_msg`, `struct catpt_module_type`, and `struct catpt_stream_runtime`. `catpt_dev` is the driver root object: it stores MMIO bases, IRQ, DMA controller, firmware-ready completion, SRAM resources, module metadata, stream list, SSP formats, and Dx context buffers. `catpt_spec` supplies platform differences such as firmware name, memory offsets, SRAM power-gate masks, and PLL shutdown callback. `CATPT_IPC_RET()` converts firmware positive statuses into Linux errors for public call sites.

## Control Flow
The header defines the call graph contracts used elsewhere: probe initializes `catpt_dev`, powers the DSP, probes DMAC, boots firmware, registers the platform component, and later runtime/system PM calls the suspend/resume helpers. PCM code allocates `catpt_stream_runtime` instances and uses IPC wrappers from `messages.h`. IRQ and IPC code use `catpt_ipc` completions and mailbox buffers.

## Dependencies
It depends on Linux DMAEngine/DW DMA definitions, IRQ return types, ALSA memory and UAPI PCM definitions, plus local `messages.h` and `registers.h`. The header intentionally exposes only driver-private APIs and is not a stable external interface.

## Integration Points
`device.c`, `dsp.c`, `ipc.c`, `loader.c`, `messages.c`, `pcm.c`, and `sysfs.c` all share this header. The exported `catpt_attr_groups` connects sysfs into the platform driver. ASoC integration comes through `catpt_register_plat_component()`, stream helpers, and `catpt_arm_stream_templates()`.

## Risks
Most fields are shared across power management, IRQ, and PCM paths, so lock ownership is important. `stream_list` must be protected by `stream_mutex` except for explicitly lockless suspend/restore assumptions. SRAM `resource` trees must remain coherent with power-gating updates. Positive IPC statuses are easy to leak unless wrapped with `CATPT_IPC_RET()`.

## Test/Build Signals
Build coverage requires the CATPT driver objects to include this header consistently. Runtime signals include successful firmware ready completion, platform component registration, stable suspend/resume, and PCM stream allocation/free without SRAM resource leaks.

# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-core.c

## Purpose
This file implements the DCMIPP platform driver and media-controller topology manager. It selects SoC-specific pipeline configurations, creates DCMIPP entities, links them, binds an external camera/bridge through async notifier, dispatches the shared IRQ to entity handlers, and manages clocks, reset, media/V4L2 device registration, and PM.

## Important APIs and Data Structures
- `struct dcmipp_device` is the top-level device object with platform resources, clocks, pipeline config, media and V4L2 devices, entity array, and async notifier.
- `struct dcmipp_ent_config`, `struct dcmipp_ent_link`, and `struct dcmipp_pipeline_config` describe entity constructors, fixed internal links, hardware revision, CSI2 capability, and clock needs.
- STM32MP13 and STM32MP25 pipeline configs both create input, byteproc, and bytecap entities; MP25 adds CSI-2 support and separate `mclk` needs.
- `dcmipp_irq_callback()` and `dcmipp_irq_thread()` fan out a single hardware IRQ to each entity's registered callbacks.
- Async notifier operations bind an external subdevice, parse bus type/width, populate the input entity bus config, create the external media link, and register the media device/subdev nodes on graph completion.

## Control Flow
Probe matches SoC data, gets reset, IRQ, MMIO, requests the threaded IRQ, resets the hardware, gets clocks, allocates the entity array, registers the parent V4L2 device, initializes the media device, creates subdevices/video entities from the pipeline config, creates internal immutable links, initializes the async graph, and enables runtime PM. When the external source binds, the driver validates supported bus types, rejects unsupported CSI-2 on non-MP25 and invalid BT.656 widths, stores parallel bus flags/width/shift or CSI type in the input entity, and creates an immutable enabled link to the input sink.

On graph completion it registers the media device and subdevice nodes. On remove it disables PM, unregisters/cleans the notifier, releases entities, unregisters and cleans the media device, and unregisters the V4L2 device. Runtime PM enables/disables `mclk` and `kclk`; system suspend/resume wraps runtime PM and pinctrl sleep/default state.

## Dependencies
The driver depends on platform resources, resets, clocks, runtime/system PM, pinctrl PM states, fwnode graph parsing, V4L2 async notifier, media-device and pad-link APIs, and the entity init/release functions declared in `dcmipp-common.h`. It matches `st,stm32mp13-dcmipp` and `st,stm32mp25-dcmipp`.

## Integration Points
This is the central integration point for all DCMIPP entity files. It links `dcmipp_input -> dcmipp_dump_postproc -> dcmipp_dump_capture`, connects an external source to input, and exposes the completed media graph to userspace. It also supplies the shared IRQ dispatch path used by bytecap and future interrupt-aware entities.

## Risks
Pipeline topology is static; adding entities or alternative paths requires updating config arrays, link arrays, and build composition together. Runtime PM enables `mclk` unconditionally through `clk_prepare_enable(dcmipp->mclk)` even when MP13 may have no separate `mclk`; this depends on clock API tolerance for NULL in the target kernel. The async bound path accepts the first parseable bus type from a list, so endpoint descriptions must be unambiguous. Entity release on partial creation must match the number of initialized entities.

## Test and Build Signals
`CONFIG_VIDEO_STM32_DCMIPP` builds this file into `stm32-dcmipp.o`. Runtime signals include successful probe, reset, IRQ request, clock acquisition for the matched SoC, media topology showing three internal entities plus external source, immutable enabled links, media-device registration on notifier completion, shared IRQ dispatch reaching bytecap, and clean remove/suspend/resume behavior.

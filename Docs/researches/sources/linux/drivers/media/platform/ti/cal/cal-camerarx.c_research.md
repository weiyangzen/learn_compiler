# Research: sources/linux/drivers/media/platform/ti/cal/cal-camerarx.c

## Purpose
This file implements the TI CAL CAMERARX CSI-2 receiver subdevice and PHY control path. It parses CSI-2 endpoint data, configures lane mapping and D-PHY timing, powers the complex I/O block, propagates stream control to the upstream source, exposes V4L2 subdevice pad operations with routing/format propagation, and registers/destroys CAMERARX media entities.

## Important APIs/Data Structures
The core object is `struct cal_camerarx`, defined in `cal.h` and used here as `phy`. It includes the CAL parent, instance index, MMIO base/resource, endpoint information, source subdevice/node references, media pads, V4L2 subdev, regmap fields, enable count, and virtual-channel lock.

Register accessors `camerarx_read()` and `camerarx_write()` target the per-CAMERARX core base. CAL top-level registers are accessed through `cal_read()`, `cal_write()`, and field helpers from the CAL core. Regmap fields configure syscon CAMERARX bits such as lane enable, mode, and control clock.

The subdevice pad ops implement stream enable/disable, media-bus code and frame-size enumeration, get/set format, set routing, and get frame descriptor. The media entity operations validate links and pad interdependencies.

## Control Flow
Creation allocates `cal_camerarx`, maps the named RX core resource for instance 0 or 1, initializes syscon regmap fields, parses the matching OF graph endpoint, initializes a V4L2 subdev with one sink and multiple source pads, finalizes subdev state, and registers it with the CAL V4L2 device.

Stream enable resolves the sink stream from routing and calls `cal_camerarx_start()`. The first enabled stream performs full PHY bring-up: obtains link frequency from the upstream source, powers the source, enables CAL error IRQs, configures lane positions/polarities, enables CAMERARX clocks/lanes, deasserts complex I/O reset, programs D-PHY timing from link frequency, forces RX mode and stop-state timing, powers the complex I/O block, enables upstream streaming, waits for reset and stop state, and enables the PPI. Additional streams only propagate stream enable upstream and increment `enable_count`.

Stream disable decrements `enable_count`. The last stream disables PPI and IRQs, powers off complex I/O, asserts reset, disables CAMERARX, disables upstream streams, and powers down the source. Format and routing operations enforce no transcoding: sink formats are clamped to CAL-supported bus codes and dimensions, then copied to the opposite source stream.

## Dependencies
The file depends on CAL core definitions in `cal.h` and `cal_regs.h`, V4L2 subdev/routing/fwnode APIs, media graph helpers, Linux regmap/syscon, clocks, OF graph parsing, and upstream subdevices that expose link frequency through controls or pixel-rate fallback.

## Integration Points
The CAMERARX subdevice sits between a remote CSI-2 source and CAL video capture entities. It passes stream enable/disable to the remote source, forwards a selected CSI-2 frame descriptor entry, and exposes source pads for downstream CAL contexts. Device tree endpoints supply lane order, lane polarity, clock lane, remote endpoint, and source node.

## Risks
Multistream link-frequency handling intentionally requires `V4L2_CID_LINK_FREQ`; fallback to a single pixel rate is disabled when multiple routes exist. `enable_count` sequencing must stay balanced across stream errors and multi-stream starts/stops. Timeout paths for complex I/O power, reset, and stop-state waits log errors but often continue. The sampled source contains duplicated or malformed-looking lines in `cal_camerarx_wait_reset()`, `cal_camerarx_regmap_init()`, and route initialization, which are build-risk signals in this snapshot.

## Test/Build Signals
Build tests should compile the `ti-cal` composite object and catch syntax issues in this file. Runtime tests should cover endpoint parsing with valid and invalid lanes, subdev registration, route initialization, format propagation on sink and source pads, frame descriptor forwarding, single-stream and multi-stream enable/disable, D-PHY timing derived from link frequency, IRQ enable/disable, i913 errata programming, and cleanup of OF node references during destroy/error paths.

# Research: sources/linux/drivers/media/platform/xilinx/xilinx-vtc.c

## Purpose
This platform driver manages the Xilinx Video Timing Controller. It registers VTC instances globally, exports lookup by device-tree phandle, and programs/stops the timing generator block.

## Important APIs/data structures
`struct xvtc_device` embeds `xvip_device`, a global-list entry, detector/generator capability flags, and a saved `xvtc_config`. Exported APIs are `xvtc_generator_start`, `xvtc_generator_stop`, `xvtc_of_get`, and `xvtc_put`. Internal helpers manage generator register writes, global registration, OF capability parsing, probe, and remove.

## Control flow
Probe allocates a VTC device, parses `xlnx,detector` and `xlnx,generator`, initializes VIP resources, logs version, and adds the instance to a mutex-protected global list. `xvtc_of_get()` parses the caller’s `xlnx,vtc` phandle and searches the list, returning `-EPROBE_DEFER` if the VTC has not probed. Generator start enables the clock, writes polarity/encoding/timing registers, and sets control bits so generator registers source all timing fields. Generator stop clears control and disables the clock.

## Dependencies
The driver depends on platform OF, clocks, the shared Xilinx VIP resource/register helpers, and a compatible `xlnx,v-tc-6.1` node. Consumer drivers depend on exported symbols from this module.

## Integration points
The TPG driver is the visible in-subset consumer, using the VTC to synthesize timing for generated patterns. Device-tree phandles connect consumers to registered VTC instances.

## Risks
`xvtc_put()` is empty, so reference semantics are informal. Generator start returns `-ENXIO` if the hardware lacks a generator. Clock enable happens in `xvip_init_resources()` at probe and again in generator start, so clock enable/disable balance depends on common clock framework semantics and cleanup order.

## Test/build signals
Build requires `CONFIG_VIDEO_XILINX_VTC`. Runtime signals include probe/version logging, successful `xvtc_of_get()` resolution, correct generator register programming, and clean unregister/resource cleanup on remove.

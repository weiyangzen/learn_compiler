# Research: sources/linux/drivers/media/platform/xilinx/xilinx-vipp.c

## Purpose
This file implements the Xilinx Video IP composite platform driver. It creates a media device, registers V4L2 infrastructure, instantiates DMA video nodes from device-tree ports, discovers subdevices through the fwnode graph, and creates media links when async binding completes.

## Important APIs/data structures
`struct xvip_graph_entity` wraps a V4L2 async connection and stores the bound media entity/subdevice. Major functions include `xvip_graph_find_entity`, `xvip_graph_build_one`, `xvip_graph_build_dma`, notifier bound/complete callbacks, `xvip_graph_parse_one`, `xvip_graph_dma_init_one`, `xvip_graph_init`, V4L2/media init/cleanup helpers, and `xvip_composite_probe/remove`.

## Control flow
Probe allocates `xvip_composite_device`, initializes media/V4L2 devices, initializes DMA channels from child port nodes with `direction` and `reg`, parses the graph recursively into async connections, and registers the notifier. When all subdevices bind, completion builds links between subdevices, then links DMA video nodes to graph entities, registers subdevice devnodes, and registers the media device.

## Dependencies
The file depends on OF graph/fwnode parsing, V4L2 async notifiers, media link creation, and the local Xilinx DMA implementation. DT requires a compatible `xlnx,video` node with a `ports` child and endpoint links to subdevices.

## Integration points
It is the central integration layer for Xilinx subdevices such as TPG, CSI-2 Rx, VTC-associated blocks, and DMA endpoints. It links external graph entities and exposes the complete media graph to userspace.

## Risks
Graph parsing returns success when initial parsing fails in one path (`xvip_graph_parse` returns `0` for a negative first parse), which may defer the error to “no subdev found.” Link creation assumes source ports are processed from output pads and skips DMA endpoints until the DMA-specific pass. Bad `direction`, missing `reg`, invalid port numbers, or missing remote entities fail probe or notifier completion.

## Test/build signals
Build requires the composite object to link with DMA and VIP helpers. Runtime signals include successful `xlnx,video` probe, video nodes for DMA ports, async notifier completion, subdevice nodes registered, media links visible, and media device registration success.

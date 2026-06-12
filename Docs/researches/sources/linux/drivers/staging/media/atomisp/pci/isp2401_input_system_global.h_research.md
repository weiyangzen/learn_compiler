# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2401_input_system_global.h

## Purpose
Defines global ISP2401 input-system stream, channel, input-port, and virtual-stream configuration types.

## Important APIs/Data Structures
Key structs include `input_system_channel_t`, `input_system_channel_cfg_t`, `input_system_input_port_t`, `input_system_input_port_cfg_t`, `isp2401_input_system_cfg_t`, `virtual_input_system_stream_t`, and `virtual_input_system_stream_cfg_t`. It also defines input buffer constants such as `NUM_OF_INPUT_BUF`, `LINES_OF_ISP_INPUT_BUF`, and `ISP_INPUT_BUF_STRIDE`.

## Control Flow
No executable flow. The structures represent the configured graph from source port through stream2mmio, ibuf controller, DMA, and optional metadata channel.

## Dependencies
Includes `system_local.h`, ISYS DMA, ibuf controller, stream2mmio, CSI RX, and pixel generator headers.

## Integration Points
Used by 2401 input-system setup code for sensor, PRBS/TPG, online/offline routing, raw packing, metadata, and linked streams.

## Risks
Many IDs must refer to consistent hardware blocks. Metadata and image channels have parallel structures and can diverge if partially configured.

## Test/Build Signals
Compile validates included hardware types. Runtime tests should cover sensor and PRBS sources, metadata enabled/disabled, and online/offline streams.

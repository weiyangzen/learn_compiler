# Research: sources/linux/drivers/media/pci/cobalt/m00514_syncgen_flow_evcnt_memmap_package.h

## Purpose
Defines the FPGA output sync-generator, flow-control, and event-counter register block for HDMI output.

## Important APIs/Data Structures
`struct m00514_syncgen_flow_evcnt_regmap` contains control, horizontal/vertical sync/backporch/active/frontporch lengths, error color, read status, and event count. Bit masks cover load parameters, sync generator enable, flow-control output enable, polarities, event counter enable/clear, 16-bpp format, error color fields, no-data status, and ready-buffer-full status.

## Control Flow
No executable flow exists. `cobalt_enable_output` programs timing registers and control bits, while streaming start/stop manages the event counter and output flow.

## Dependencies
Depends on exact FPGA register layout and V4L2 DV timing fields.

## Integration Points
Addressed through `COBALT_TX_BASE(cobalt)`. It is the hardware endpoint for V4L2 video output streams and Cobalt log-status output diagnostics.

## Risks
Output timing registers must match the programmed CPLD pixel clock and subdevice format. Format bit naming is limited to 16-bpp versus non-16-bpp, so callers must map pixel formats correctly.

## Test/Build Signals
Runtime validation includes working HDMI output at 1080p60 and other accepted timings, no-data/ready-buffer status in logs, and event count progression during output streaming.

# Research: sources/linux/drivers/media/platform/ti/omap3isp/omap3isp.h

## Purpose
`omap3isp.h` defines public bus-configuration structures for OMAP3 ISP sensor/input interfaces. It describes parallel, CCP2, and CSI-2 interface wiring, lane polarity, and protocol options used when platform or board data configures the ISP receiver side.

## Important APIs/Data Structures
`enum isp_interface_type` identifies supported physical/logical interfaces. `struct isp_parallel_cfg` encodes parallel bus lane shift, pixel clock polarity, sync polarities, data polarity, and BT.656 embedded sync. Anonymous enums define CCP2 physical layer and protocol mode constants. `struct isp_csiphy_lane` and `struct isp_csiphy_lanes_cfg` describe lane position and polarity for one or two data lanes plus clock lane. `struct isp_ccp2_cfg`, `struct isp_csi2_cfg`, and `struct isp_bus_cfg` compose the full bus configuration union.

## Control Flow
The header contains no executable flow. Configuration consumers inspect `isp_bus_cfg.interface` and then select the matching union member to program parallel, CCP2, or CSI-2 receiver hardware.

## Dependencies
The file has minimal dependencies and relies on fixed-width integer types being available to includers. It is independent of the resizer/stat/video implementation files in this work item, but it defines input-side configuration data that those pipeline components ultimately depend on for valid frame delivery.

## Integration Points
The structures are integration contracts between platform data or sensor connection descriptions and ISP receiver setup code. Downstream video pipelines rely on these settings indirectly because incorrect lane, polarity, or interface selection prevents frames from reaching processing blocks such as statistics, preview, or resizer modules.

## Risks
Most fields are hardware bitfields, so ABI layout and value interpretation matter. Incorrect lane polarity/position or sync polarity can produce no link, corrupted frames, or field/sync errors. The union is intentionally named `bus` for older compiler compatibility, so changing its shape could affect initializers.

## Test/Build Signals
Build signals come from successful compilation of board/platform or receiver code using these structures. Runtime signals include sensor link bring-up, CSI/CCP2/parallel receiver lock, correct frame dimensions and sync behavior, and downstream media pipeline streaming.

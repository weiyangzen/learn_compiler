# Research: sources/linux/drivers/pmdomain/imx/imx8m-blk-ctrl.c

## Purpose
This file implements i.MX8M block-control PM-domain providers for VPU, display, and media blocks. It sequences bus-domain runtime PM, upstream GPC domains, block reset and clock-enable registers, optional MIPI PHY reset bits, interconnect bandwidth requests, and bus-domain notifiers needed for ADB handshakes.

## Important APIs/Data Structures
`struct imx8m_blk_ctrl` owns the device, bus-domain notifier, attached bus power device, regmap, domain array, and onecell provider data. `struct imx8m_blk_ctrl_domain_data` describes each exposed subdomain name, clocks, interconnect paths, upstream GPC domain name, reset mask, clock mask, and optional MIPI PHY reset mask. `struct imx8m_blk_ctrl_domain` embeds `struct generic_pm_domain` and stores clocks, interconnect paths, upstream power device, and backpointer.

The central callbacks are `imx8m_blk_ctrl_power_on`, `imx8m_blk_ctrl_power_off`, `imx8m_blk_ctrl_probe`, `imx8m_blk_ctrl_remove`, system sleep helpers, and SoC/block notifiers for VPU, display, and media variants.

## Control Flow
Probe maps block-control registers, creates the regmap, attaches the named `bus` PM domain, allocates domain objects, resolves clocks/interconnects/upstream GPC domains, initializes each genpd as off, applies a separate lock class for nested genpd locking, registers a onecell provider, registers a notifier on the bus domain, and populates child devices.

Power-on resumes the bus domain, asserts reset, enables clocks and block clock bits, resumes the upstream GPC domain, delays for reset propagation, releases reset and optional MIPI PHY reset, sets interconnect bandwidth, then disables temporary upstream clocks. Power-off asserts reset, clears block clock bits, puts the upstream GPC domain, and releases the bus domain. Bus-domain notifiers prepare ADB handshake state and apply fuse or QoS-priority register programming for VPU/media/display blocks.

## Dependencies
The driver depends on generic PM domains, named PM-domain attachment, runtime PM, notifiers from the genpd core, MMIO regmap, clocks, interconnect bulk APIs, OF platform population, delays, and dt-binding domain indices for i.MX8MM, i.MX8MN, i.MX8MP, and i.MX8MQ.

## Integration Points
It binds to `fsl,imx8mm-vpu-blk-ctrl`, `fsl,imx8mm-disp-blk-ctrl`, `fsl,imx8mn-disp-blk-ctrl`, `fsl,imx8mp-media-blk-ctrl`, `fsl,imx8mq-vpu-blk-ctrl`, and `fsl,imx8mp-vpu-blk-ctrl`. It consumes GPCv2 domains by name and exposes finer-grained onecell domains to media/display/VPU child devices.

## Risks
The sequencing deliberately uses runtime PM to control upstream domains rather than strict genpd hierarchy, so lockdep classes and notifier ordering are important. Missing interconnect paths are tolerated except for deferral, which may leave NoC QoS unconfigured. `pm_runtime_get_sync` error paths must put no-idle references correctly. SoC-specific masks are dense and mistakes can hold reset or clock the wrong sub-block. This source snapshot includes duplicated tokens in the bus-domain attach and one domain name, which is a build-risk signal.

## Test/Build Signals
Build with `CONFIG_IMX8M_BLK_CTRL`, common clock, interconnect, runtime PM, and GPCv2 support. Runtime tests should cycle each domain, validate upstream GPC/bus PM reference balance, check notifier behavior on bus domain on/pre-off/off, exercise missing ICC paths, run system suspend/resume, and verify child device probing under each compatible.

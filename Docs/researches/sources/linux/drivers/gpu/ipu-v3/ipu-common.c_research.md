# Research: sources/linux/drivers/gpu/ipu-v3/ipu-common.c

## Purpose
This file is the central IPUv3 core driver. It probes the IPU platform device, maps core and IDMAC registers, resets IPU memory, creates the IPU interrupt domain, initializes all IPU submodules, creates child client devices, registers the optional PRE/PRG platform drivers, and exports common helpers for channel allocation, module enable/disable, IDMAC buffer control, muxing, FSU links, IRQ mapping, and diagnostics.

## Important APIs/Data Structures
- `struct ipu_soc` is populated here with device, type, registers, IRQs, locks, channels, clocks, and submodule private pointers.
- `struct ipuv3_channel` instances are allocated by `ipu_idmac_get()` and tracked in `ipu->channels`.
- `struct ipu_devtype` describes SoC-specific MMIO offsets and IPU type for i.MX51, i.MX53, i.MX6Q, and i.MX6QP-compatible devices.
- Exported helpers include `ipu_get_num()`, `ipu_srm_dp_update()`, colorspace conversion helpers, `ipu_degrees_to_rot_mode()`, IDMAC buffer/channel helpers, `ipu_module_enable()/disable()`, mux helpers, FSU link helpers, `ipu_map_irq()`, `ipu_idmac_channel_irq()`, and `ipu_dump()`.
- `client_reg[]` describes the platform child devices created for CSI0, CSI1, DI0/DC5/DP sync CRTC, and DI1/DC1 CRTC.

## Control Flow
`ipu_probe()` validates device-tree match data, IRQs, and memory resources, allocates `struct ipu_soc`, resolves the optional PRG phandle for i.MX6QP DRM builds, maps CM and IDMAC registers, enables the bus clock, resets the device and IPU memory, initializes IRQ handling, writes default display-generation timing, initializes submodules in a fixed order, then creates client platform devices for present graph port nodes. Failure unwinds submodules, IRQs, and the clock in reverse order.

IDMAC helpers manage channel lifetime through a mutex-protected list, configure double buffering and current-buffer reset, set buffer-ready bits, enable/disable channels, poll busy state, set watermarking, and configure channel lock bursts. Module helpers modify `IPU_CONF` and DI counter release bits under `ipu->lock`. IRQ setup creates a linear irqdomain over `IPU_NUM_IRQS`, masks/clears all supported interrupt status bits, configures generic IRQ chips, and attaches chained handlers for sync and error parent IRQs.

## Dependencies
This file depends on Linux platform, clock, reset, IRQ domain/generic chip, chained IRQ, device-tree graph, list, mutex, spinlock, DRM fourcc, and `<video/imx-ipu-v3.h>`. It calls submodule init/exit functions in CPMEM, CSI, IC, VDI, image-convert, DI, DC, DMFC, DP, and SMFC, plus optional PRE/PRG drivers under DRM.

## Integration Points
The platform driver matches `fsl,imx51-ipu`, `fsl,imx53-ipu`, `fsl,imx6q-ipu`, and `fsl,imx6qp-ipu`. Child platform devices named `imx-ipuv3-csi` and `imx-ipuv3-crtc` connect the core to V4L2/DRM clients through platform data and device-tree port nodes. Exported symbols are the shared API used by IPU display, capture, image conversion, and memory-parameter modules.

## Risks
- `ipu_idmac_disable_channel()` and buffer-ready manipulation rely on write-one-to-clear behavior and undocumented current-buffer reset semantics.
- `ipu_idmac_lock_enable()` is restricted to documented channel mappings and IPUV3H; relaxing it can break older IPU variants.
- Probe ordering matters because later modules depend on earlier private pointers and register mappings.
- IRQ `unused[]` masks encode hardware knowledge; incorrect masks can expose reserved interrupt bits or miss real events.
- Child device IDs are allocated from a global counter, so ordering and port-node association must stay stable for clients.

## Test/Build Signals
Build signals include successful compilation of the aggregate driver with i.MX5/i.MX6 and compile-test configs. Runtime signals include `dev_info("%s probed")`, successful bus clock enable, no submodule init failure messages, valid `/proc/interrupts` mappings for IPU child IRQs, and successful client device creation for graph ports. Debug output from `ipu_dump()` is useful when validating IDMAC and flow registers.

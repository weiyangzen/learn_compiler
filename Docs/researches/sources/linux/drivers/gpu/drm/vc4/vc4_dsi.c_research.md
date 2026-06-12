# Research: sources/linux/drivers/gpu/drm/vc4/vc4_dsi.c

## Purpose

`vc4_dsi.c` implements the VC4 MIPI DSI host, DRM bridge, and DRM encoder component for DSI0/DSI1 variants. It handles DSI register programming, PHY timing, ULPS transitions, command transfers, bridge attachment, clock exposure, interrupts, and the BCM2835 DSI1 DMA-write workaround.

## Important APIs and Data Structures

- `struct vc4_dsi_variant` describes port number, broken AXI workaround requirement, debugfs file name, and register list.
- `struct vc4_dsi` combines `vc4_encoder`, `mipi_dsi_host`, DRM bridge objects, mapped registers, optional DMA resources for register writes, clock handles, fixed-factor PHY clocks, panel/bridge connection state, transfer completion state, and debugfs regset.
- `vc4_dsi_host_ops` provides `.attach`, `.detach`, and `.transfer`.
- `vc4_dsi_bridge_funcs` provides bridge atomic state helpers, pre-enable/enable/disable/post-disable, attach, and mode fixup.
- `vc4_dsi_driver` is the exported platform driver.
- Register macros abstract DSI0 versus DSI1 offsets and bit names through `DSI_PORT_READ()`, `DSI_PORT_WRITE()`, and `DSI_PORT_BIT()`.

## Control Flow

Platform probe allocates a DRM bridge-backed `vc4_dsi`, stores the platform device, configures bridge metadata, registers a MIPI DSI host, and waits for a panel/device to attach. Host attach records lanes, channel, mode flags, and pixel format; it derives DSI packet format and pixel divider, currently accepts only video mode, adds the DRM bridge, and registers the component. Host detach reverses that bridge/component registration.

Component bind acquires a bridge reference, reads OF variant data, sets encoder type to DSI0 or DSI1, maps registers, validates the ID register, optionally sets up coherent DMA memory and a memcpy DMA channel for the broken DSI1 AXI write path, initializes interrupts and transfer completion, gets escape/PHY/pixel clocks, resolves the downstream bridge, sets the escape clock to 100 MHz, exposes fixed-factor PHY clocks to OF, initializes the DRM encoder, enables runtime PM, and attaches the internal DSI bridge.

Bridge pre-enable runtime-resumes the device, reads the adjusted CRTC mode, sets the PHY PLL rate, resets DSI FIFOs, clears status, programs analog PHY power/reset and lane state, enables clocks, sets the pixel clock to the DSI byte clock, calculates D-PHY timing values, programs HS/LP timing registers and timeouts, configures command payload FIFO use, ungates the block, exits ULPS, and programs display mode or command mode. Bridge enable sets `DSI_DISP0_ENABLE`; disable clears it; post-disable turns off clocks and drops runtime PM.

Host transfer builds a MIPI DSI packet, splits long payloads between command and pixel FIFOs, configures TX/RX packet control, enables the completion interrupt, writes packet header/control, waits for `xfer_completion`, reads RX data for replies, and resets FIFOs on failure. IRQ handling clears status, logs protocol/timeout errors, completes transfers on packet completion or turnaround, and uses a threaded handler for DMA-register-write variants.

## Dependencies

The file depends on Linux clock provider/consumer, completion, component, DMA mapping/engine, OF/address, platform, runtime PM, and IO APIs. DRM dependencies include atomic bridge helpers, bridge, EDID, MIPI DSI, OF bridge lookup, panel, printer, probe helper, and simple KMS helper headers. VC4 dependencies include shared encoder types, register macros, debugfs helpers, and `vc4_ioremap_regs()`.

## Integration Points

- `vc4_drv.c` registers `vc4_dsi_driver` as a component driver.
- CRTC routing uses `VC4_ENCODER_TYPE_DSI0` or `VC4_ENCODER_TYPE_DSI1` to connect PixelValves to the DSI encoder.
- The MIPI DSI host API lets panel drivers attach and send DCS/generic commands through `vc4_dsi_host_transfer()`.
- The DRM bridge chain connects the internal DSI bridge to the downstream panel/bridge from device tree.
- CPRMAN consumes PHY fixed-factor clocks registered by `vc4_dsi_init_phy_clocks()`.
- Debugfs exposes `dsi0_regs` or `dsi1_regs` during encoder late registration.

## Risks

The pre-enable sequence is highly hardware-specific and interleaves clock, reset, PHY, ULPS, FIFO, and timeout programming; partial failures often log and return without full local unwinding. BCM2835 DSI1 register writes may need DMA and a threaded interrupt path because normal ARM writes are unreliable. Host attach returns success for unsupported formats or non-video modes after logging, which can hide configuration mistakes. Long-packet FIFO splitting assumes pixel FIFO depth and warns if exceeded. Mode fixup changes horizontal timing to satisfy integer PLL dividers, so downstream devices must tolerate the adjusted clock/blanking.

## Test and Build Signals

Build signals include successful compilation with MIPI DSI, DRM bridge, DMAengine, clock provider, and OF APIs. Runtime signals include successful ID reads, bridge/panel attachment, DSI command transfer completions, no repeated timeout/error IRQ logs, correct debugfs register dumps, working 100 MHz escape clock setup, visible OF PHY clocks, and panel video enable/disable through the bridge atomic sequence.

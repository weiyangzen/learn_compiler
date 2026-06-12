# Research: sources/linux/drivers/media/platform/renesas/rcar-csi2.c

## Purpose
This file implements the Renesas R-Car MIPI CSI-2 receiver V4L2 subdevice. It receives CSI-2 D-PHY or C-PHY input from a remote sensor or bridge, programs SoC-specific CSI-2/PHY registers, exposes sink/source media pads, and forwards enabled streams toward either R-Car VIN or the Gen4 ISP path.

## Important APIs/data structures
- `struct rcar_csi2` stores device resources, the V4L2 subdevice, pads, async notifier, remote endpoint, virtual-channel routing, stream count, lane count, lane swap, and C-PHY line order.
- `struct rcar_csi2_info` is the per-compatible hardware descriptor with register layout, PHTW/PHY init callbacks, receiver start callback, standby callback, lane/channel capability flags, and ISP integration mode.
- `struct rcar_csi2_format`, `rcar_csi2_formats[]`, and `rcsi2_code_to_fmt()` map media bus codes to CSI-2 datatypes and bits per pixel.
- `rcsi2_enable_streams()`, `rcsi2_disable_streams()`, `rcsi2_set_pad_format()`, and `rcsi2_init_state()` implement V4L2 subdev pad behavior.
- `rcsi2_start_receiver_gen3()`, `rcsi2_start_receiver_v4h()`, and `rcsi2_start_receiver_v4m()` contain the generation-specific receiver bring-up flows.
- `rcsi2_irq()` and `rcsi2_irq_thread()` handle transfer errors by clearing status and restarting the receiver.

## Control flow
Probe allocates `struct rcar_csi2`, selects `rcar_csi2_info` from OF data with an r8a7795 ES2 override, maps registers, requests a threaded IRQ, gets reset control, parses endpoint bus/lane properties, registers an async notifier for the remote source, initializes media pads, enables runtime PM, finalizes the subdevice, and registers it. When the remote binds, the driver creates an immutable source-to-sink link.

Streaming starts when the first source stream is enabled. `rcsi2_start()` exits standby, calls the SoC-specific receiver setup, then enables stream 0 on the upstream remote subdevice. Gen3 setup configures virtual-channel/datatype matching, field detection, lane swap, PHTW and PHY PLL tables, PHY control, interrupts, and optional post-init. Gen4/V4H and V4M setup performs link/PHY reset, lane count, D-PHY or C-PHY mode, APB/PHTW register programming, calibration polling, stop-state polling, and FRXM release. Disabling the final stream enters standby and disables the upstream stream.

## Dependencies
The driver depends on Linux platform devices, reset control, runtime PM, OF/fwnode graph parsing, V4L2 subdev state/streams APIs, V4L2 async notifiers, media-controller pads/links, MIPI CSI-2 datatype definitions, IRQ handling, and MMIO accessors. It is connected downstream to VIN or ISP through media links rather than direct C calls.

## Integration points
Device tree supplies compatible data, port 0 endpoint 0, MIPI lane count, bus type, lane swap, and optional C-PHY line order. R-Car VIN uses the four-source-pad mode and `rcsi2_link_setup()` to map CSI-2 virtual channels to VIN output channels based on remote VIN `renesas,id`. R-Car ISP uses the two-pad mode through `info->use_isp`. Upstream sensor/bridge drivers provide link frequency, media bus format, and streaming control.

## Risks
PHY timing tables and magic register sequences are hardware-sensitive; wrong Mbps table entries or register layouts can prevent lane lock. Stream reference counting is simple and assumes stream mask `1`; multi-stream expansion would need more state. Remote `get_mbus_config` and link-frequency reporting can reject valid boards if endpoint data is incomplete. Error recovery restarts the receiver in the IRQ thread and can disrupt active pipelines if failures are persistent. VC routing depends on media link setup and VIN `renesas,id` properties.

## Test/build signals
Build coverage comes from compiling the `rcar-csi2` platform driver with media-controller and V4L2 subdev support. Runtime signals include probe logging lane count, successful async remote binding, valid media links, successful `VIDIOC_STREAMON` through VIN/ISP pipelines, no PHY calibration or LP-11 timeout messages, no repeated transfer-error restarts, and successful format propagation on sink/source pads.

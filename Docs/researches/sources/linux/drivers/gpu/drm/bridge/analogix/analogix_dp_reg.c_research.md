# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c

## Purpose
This file is the MMIO register access layer for the Analogix DP core. It programs analog power, PLL, interrupts, HPD, AUX, link settings, training patterns, video format/timing, scrambling, PSR CRC/VSC packets, and AUX transactions.

## Important APIs/Data Structures
- Public functions operate on `struct analogix_dp_device` and are declared in `analogix_dp_core.h`.
- Power helpers include `analogix_dp_set_pll_power_down()` and `analogix_dp_set_analog_power_down()`.
- Link helpers include bandwidth/lane setters/getters, lane training setters/getters, enhanced mode, training pattern, and macro reset.
- Video helpers include mute/stop/start, color format, CR/MN, timing source, master/slave mode, stream-clock checks, and stream-on checks.
- AUX helper `analogix_dp_transfer()` converts DRM DP AUX messages to MMIO commands and data-buffer accesses.
- PSR helpers enable CRC and send VSC SDP state packets.

## Control Flow
Initialization calls reset video, disable functional blocks, initialize analog parameters, clear/mask interrupts, configure HPD, and initialize AUX. Bridge enable later powers all analog blocks, powers PLL, enables AUX and SerDes clock domains, waits for PLL lock, sets rate/lane count, writes per-lane training values, and configures training patterns.

The AUX transfer path clears the data buffer, encodes request type and length, writes the 20-bit address, writes outgoing bytes, starts `AUX_EN`, polls for command completion and reply interrupt, clears interrupts, maps timeout or hardware AUX errors to errno, reads incoming bytes, sets the appropriate native/I2C ACK or defer reply, and resets AUX on error.

Video configuration writes mode-derived color/depth/range/coefficients, waits for slave input clock stability, configures calculated M/N, selects captured timing, unmutes, enables slave mode, starts video, and polls stream-valid status. PSR writes SDP header and payload registers, enables reused SPD InfoFrame transmission, and optionally polls sink PSR status.

## Dependencies
- Linux IO, polling, delay, GPIO, PHY, and device APIs.
- DRM DP helper constants and Analogix platform data helpers.
- Local register constants from `analogix_dp_reg.h`.

## Integration Points
- Called by `analogix_dp_core.c` during probe resume, bridge enable/disable, link training, AUX transfer, interrupt handling, and PSR.
- If a PHY object exists, link rate, lane count, and per-lane swing/pre-emphasis are mirrored through `phy_configure()`.
- Rockchip device types use alternate power registers and PLL programming.

## Risks
- MMIO writes use fixed magic values and SoC-specific branches; wrong device type can program the wrong power/PLL layout.
- `analogix_dp_set_link_bandwidth()` only writes 1.62 and 2.7 Gbps values to the register, while PHY configuration uses `link_train.link_rate`; 5.4 Gbps support depends on platform behavior.
- AUX polling is synchronous and can stall up to timeout values when the sink or hardware misbehaves.
- Error handling often reinitializes AUX but leaves higher layers to retry or fail.
- Register fields include active-low function-enable bits, increasing the chance of inverted logic mistakes.

## Test/Build Signals
- Build validation catches prototype/register macro drift.
- Runtime signals include PLL lock polling, HPD status, successful AUX DPCD reads, link training register updates, video stream valid status, and PSR status polling.
- Logs report AUX enable/reply timeouts, AUX status errors, PHY configuration failures, missing input clock, and failed PSR application.

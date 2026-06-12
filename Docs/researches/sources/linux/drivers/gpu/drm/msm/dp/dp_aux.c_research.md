# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_aux.c

## Purpose
`dp_aux.c` implements the MSM DisplayPort AUX adapter, including AUX transfer serialization, hardware FIFO programming, HPD control/status, interrupt completion, EDID transaction workarounds, PHY recalibration on repeated failures, and registration with DRM's `drm_dp_aux` framework.

## Important APIs/Data Structures
The private `struct msm_dp_aux_private` stores device, AUX MMIO base, PHY, mutex, completion, error state, retry count, command flags, EDID offset/segment tracking, transfer enable state, and embedded `struct drm_dp_aux`. Public functions include `msm_dp_aux_get()`, `msm_dp_aux_put()`, register/unregister, init/deinit, ISR, transfer enable, reconfig, HPD enable/disable, HPD interrupt enable/disable, HPD status, and link-connected query. Local helpers cover hardware reset/enable/disable, FIFO TX/RX, EDID helper writes, and transfer execution.

## Control Flow
The DRM AUX transfer callback resumes runtime PM, locks the AUX mutex, checks initialization and DP connection/transfer enablement, updates EDID segment/offset state, performs helper writes for non-compliant EDID reads, configures read/write and I2C/native flags, writes command/address/data into the hardware FIFO, starts the transaction, and waits up to 250 ms for ISR completion. The ISR validates that a command is busy, decodes one AUX error/done condition, clears hardware interrupts as needed, stores `aux_error_num`, and completes the wait. Transfer then maps the result to native or I2C ACK/NACK/DEFER replies, reads FIFO data for reads, resets AUX on failures while connected, and calibrates the PHY after repeated native failures.

## Dependencies
The file depends on Linux delay, iopoll, PHY APIs, mutexes, completions, runtime PM, DRM DP AUX helpers, and DP register definitions. It uses `drm_dp_aux_init/register/unregister`, DPCD request/reply constants, and PHY calibration.

## Integration Points
DP panel/link detection, EDID reads, link training DPCD access, and compliance operations use the returned `drm_dp_aux`. DP controller ISR delegates AUX bits to `msm_dp_aux_isr()`. HPD status helpers integrate with DP display hotplug logic, and `wait_hpd_asserted` is wired into the DRM AUX object.

## Risks
The expression used to detect I2C reads combines request bits with bitwise AND and may be subtle because native/I2C constants are masks rather than booleans. AUX reset also clears pending HPD interrupts, so reset-on-failure can interact with hotplug handling. Transfer enable gating differs for eDP and external DP. FIFO size limits and address-only message handling must match DRM AUX expectations. ISR assumes at most one non-done error bit and only warns otherwise.

## Test/Build Signals
Runtime signals include successful EDID reads, DPCD reads/writes during link training, correct timeout/NACK/DEFER replies, no long timeouts when external DP is disconnected, HPD interrupts delivered only when unmasked, and PHY recalibration after repeated native failures. Build coverage requires DRM DP helper and PHY APIs.

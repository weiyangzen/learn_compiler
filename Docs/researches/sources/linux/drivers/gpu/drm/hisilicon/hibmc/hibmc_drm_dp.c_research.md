# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_dp.c

## Purpose
- Implements the DRM connector and encoder glue for the hibmc DisplayPort output.
- Handles EDID/DPCD-based detection, mode validation, encoder enable/disable, AUX registration, HPD interrupts, and DP object initialization.

## Important APIs/Data Structures
- Connector helpers provide `.get_modes`, `.detect_ctx`, and `.mode_valid_ctx`.
- Connector funcs provide atomic state operations, late/early AUX registration, debugfs init, and fill modes.
- Encoder helpers implement atomic enable/disable through DP prepare, mode set, and display enable.
- `hibmc_dp_hpd_isr()` is the threaded HPD interrupt handler shared with the PCI interrupt path.
- `hibmc_dp_init()` initializes DP hardware, encoder, connector, helper hooks, and polling mode.

## Control Flow
- Mode discovery reads EDID through `drm_edid_read()`, updates connector state, adds EDID modes, and frees the EDID object.
- Detection first honors cached HPD-out status from interrupts, then reads DPCD caps/descriptor/downstream info; branch devices require sink-count/HPD evidence.
- Mode validation compares requested pixel bandwidth (`clock * bpp`) against current DP link rate and lane count.
- Encoder enable disables output, runs `hibmc_dp_mode_set()`, and turns output back on; disable turns the DP stream off.
- HPD ISR interprets the saved interrupt status as plug or unplug, configures HPD or resets link state, polls expected HPD status, and emits a connector HPD event.

## Dependencies
- Depends on DRM EDID, DP AUX, connector helper, atomic helper, and simple KMS APIs.
- Calls the low-level DP hardware APIs declared in `dp_hw.h` and uses local DP constants for link bandwidth math.

## Integration Points
- Initialized from `hibmc_kms_init()` only when the DP SerDes register indicates a DP block exists.
- Uses the DP AUX object's DDC adapter for connector initialization and EDID reads.
- HPD status is fed by the MSI handler in `hibmc_drm_drv.c`, which stores `priv->dp.irq_status` and wakes this threaded handler.

## Risks
- Detection for branch devices depends on downstream-port HPD and sink-count reads; incomplete branch behavior can cause false disconnects.
- Link bandwidth validation uses currently cached link caps, which may be defaults until training/DPCD updates occur.
- `hibmc_dp_hpd_isr()` returns `-ENODEV` from an `irqreturn_t` path if `drm_dev_enter()` fails, which is semantically unusual.
- AUX registration is delayed until connector late-register; ordering must match EDID/debugfs/user access expectations.

## Test/Build Signals
- Build verifies connector/encoder helper signatures and DP helper use.
- Runtime signals include EDID mode enumeration, DP branch detection, HPD plug/unplug events, mode validation failures with high clocks, and successful stream enable after link training.

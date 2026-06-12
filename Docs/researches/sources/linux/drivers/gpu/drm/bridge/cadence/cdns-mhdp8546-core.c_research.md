# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-core.c

## Purpose

This file implements the Cadence MHDP8546 DisplayPort bridge driver. It loads firmware, exposes a DP AUX channel, manages HPD and link training, configures SST video transport, provides DRM bridge operations, and integrates optional HDCP and SoC platform wrappers.

## Important APIs/Data Structures

- `struct cdns_mhdp_device` from the header is the runtime state for MMIO, SAPB, firmware status, bridge, connector, AUX, link capabilities, host/sink caps, locks, work items, and HDCP.
- `cdns_mhdp_bridge_funcs` provides atomic enable/disable/check, attach/detach, HPD, EDID, detect, mode validation, and state management.
- `cdns_mhdp_transfer()` backs `drm_dp_aux` operations through firmware mailbox commands.
- Mailbox helpers wrap firmware register, DPCD, HPD, and EDID commands.
- Link training helpers perform clock recovery, channel equalization, voltage/pre-emphasis adjustment, lane/rate fallback, and framer enablement.
- Work items handle HPD updates and userspace modeset retry when link training or bandwidth checks fail.

## Control Flow

- `cdns_mhdp_probe()` allocates the bridge object, enables the functional clock, maps core MMIO and optional SAPB HDCP registers, gets the PHY, initializes locks/AUX/workqueues, runs platform `init`, programs firmware clock registers, installs the IRQ handler, initializes host capabilities, initializes the PHY, starts asynchronous firmware loading, initializes HDCP if possible, and adds the DRM bridge.
- `cdns_mhdp_fw_cb()` activates firmware after `request_firmware_nowait()`, checks keepalive/version, marks hardware ready under `start_lock`, enables HPD interrupts, wakes waiters, and notifies the bridge if already attached.
- `cdns_mhdp_attach()` registers DP AUX and requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, then marks the bridge attached and enables HPD events if firmware is ready.
- On atomic enable, the driver ensures the connector is available, runs link training if plugged and not already linked, calls platform `enable`, enables the VIF clock, optionally starts HDCP, verifies bandwidth, configures SST video and TU/framer registers, records the current mode, and marks the bridge enabled.
- HPD IRQ handling reads software events, schedules HPD work for `CDNS_DPTX_HPD`, and wakes software-event waiters for other firmware events such as HDCP.
- `cdns_mhdp_update_link_status()` detects unplug/pulse events, powers down or retrains the link as needed, and reprograms the current mode if the bridge is enabled.
- Removal detaches the bridge, waits briefly for firmware readiness, requests firmware stop, exits the PHY, calls platform `exit`, disables runtime PM, and flushes bridge work.

## Dependencies

- DRM bridge, connector, EDID, DP AUX, DPCD, and DP link training helpers.
- Linux firmware loading, MMIO, IRQ, wait queues, workqueues, mutex/spinlock, runtime PM, and PHY APIs.
- Optional HDCP implementation in `cdns-mhdp8546-hdcp.c`.
- Optional J721E platform data and ops from `cdns-mhdp8546-j721e.c`.
- Firmware blob named by `FW_NAME` and core register definitions in `cdns-mhdp8546-core.h`.

## Integration Points

- Device tree compatibles include generic `cdns,mhdp8546` and optional `ti,j721e-mhdp8546`.
- The DRM bridge reports DisplayPort type and supports HPD, EDID, detect, input bus format, and no-connector attach.
- DP AUX users, EDID reads, DPCD link training, and HDCP all serialize mailbox access with `mbox_mutex`.
- Platform wrappers can set input bus flags and program SoC routing at enable/disable.
- The HDCP helper shares `sw_events`, mailbox access, connector content-protection state, and bridge enable flow.

## Risks

- Firmware loading is asynchronous; attach, HPD enable, and removal rely on `start_lock`, `hw_state`, and wait queues to avoid races with `drm_bridge->dev`.
- Link training mutates rate/lane state under `link_mutex`; bypassing that lock risks inconsistent bandwidth, bridge enable, or HPD retrain behavior.
- AUX and HDCP share mailbox hardware; missing `mbox_mutex` protection can corrupt firmware command streams.
- Removal explicitly ignores pending HDCP work in a comment, so HDCP lifetime assumptions need care.
- Atomic check can run before a connector is cached; HDCP property logic depends on `mhdp->connector` being valid after enable.
- Modeset retry work assumes `mhdp->connector` is non-NULL when scheduled.

## Test/Build Signals

- Build should include `MODULE_FIRMWARE(FW_NAME)` and optional `CONFIG_DRM_CDNS_MHDP8546_J721E`/HDCP paths.
- Probe success requires firmware keepalive, supported firmware version, PHY init, and IRQ registration.
- Runtime signals include DP AUX DPCD reads, EDID reads, HPD notifications, and successful link training messages.
- Mode validation should reject bandwidth-heavy modes for the current lane/rate/bpp.
- Hotplug pulse testing should distinguish healthy link status from retraining and userspace link-status-bad retry.

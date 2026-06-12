# Research: sources/linux/drivers/gpu/drm/msm/dsi/dsi_manager.c

## Purpose

`dsi_manager.c` coordinates one or two MSM DSI controllers at the DRM bridge level. It owns global DSI registration state, parses bonded/synchronized dual-DSI policy, registers MIPI hosts in the required order, sequences PHY and host power for standalone and bonded modes, creates bridge connectors, validates modes against byte-clock OPPs and DSC constraints, and synchronizes command transfers across dual links.

## Important APIs/Data Structures

- `struct msm_dsi_manager` stores `dsi[DSI_MAX]`, `is_bonded_dsi`, `is_sync_needed`, and `master_dsi_link_id`.
- Global `msm_dsim_glb` is the singleton manager state.
- `struct dsi_bridge` embeds `struct drm_bridge` and stores the DSI id.
- Public APIs include `msm_dsi_manager_register()`, `_unregister()`, `_connector_init()`, `_cmd_xfer()`, `_cmd_xfer_trigger()`, `_tpg_enable()`, `msm_dsi_is_bonded_dsi()`, `msm_dsi_is_master_dsi()`, and `msm_dsi_get_te_source()`.
- Bridge callbacks include attach, pre-enable, post-disable, mode-set, and mode-valid.

## Control Flow

Registration stores the DSI pointer by id, parses OF flags `qcom,dual-dsi-mode`, `qcom,master-dsi`, and `qcom,sync-dual-dsi`, then sets up components. Standalone setup marks the PHY standalone, programs host PHY mode, and registers the MIPI host. Bonded setup waits until both DSI objects are present, marks DSI_0 as clock master and DSI_1 as clock slave, assigns host PHY modes, registers the slave link first, and then registers the master link.

Bridge pre-enable does nothing for a bonded non-master link. For standalone or master, it enables PHYs, powers on host 0 and optionally host 1, enables IRQs, and then enables the host engines. Post-disable disables engines, IRQs, saves PLL state for the active PHY, powers off hosts, and disables PHYs. PHY enable handles bonded reset ordering by resetting both PHYs and enabling both before any PLL clock operation; PHY disable waits until both bonded links have requested disable.

Mode set is ignored on the bonded non-master link, but otherwise programs the adjusted mode into the active host and the peer host for bonded DSI. Mode validation computes byte clock through the host, checks optional OPP constraints, and delegates DSC validation to the host. Connector init allocates the manager bridge, attaches it to the encoder, creates a bridge connector, and attaches the connector to the encoder.

Command transfer rejects empty TX buffers as no-op. In synchronized dual-DSI writes, DSI_0 prepares without triggering and returns success length; the DSI_1 path prepares both hosts, performs TX/RX on the triggering host, and restore paths unwind both. Triggering commits DMA to DSI_0 first when sync is needed, then commits the current host; DSI_0 trigger calls return false so the caller does not wait for completion there.

## Dependencies

The file depends on DRM bridge connector helpers, DRM bridge APIs, OPP lookup APIs, OF property parsing, MSM KMS declarations, and host/PHY APIs from `dsi.h`.

## Integration Points

- `dsi.c` registers and unregisters controllers with the manager and calls connector init during modeset.
- `dsi_host.c` calls manager command transfer and trigger functions from MIPI host transfer paths.
- PHY drivers are sequenced through `msm_dsi_phy_set_usecase()`, enable/disable, and PLL save state.
- DRM atomic bridge sequencing invokes pre-enable, mode-set, mode-valid, and post-disable.
- Downstream panel/bridge attachment is performed by the bridge attach callback using `msm_dsi->next_bridge`.

## Risks

- Manager state is global and supports only two DSI controllers; registration order and cleanup must not leave stale bonded flags or pointers.
- Bonded DSI constants differ by role: DSI_0 is clock master, DSI_1 is clock slave and encoder master, while the master link is read from DT.
- Synchronized command writes rely on asymmetric DSI_0/DSI_1 behavior; changing command ordering can desynchronize panel halves.
- PHY enable/disable reference state is manual through `phy_enabled` booleans, so error paths must keep both links consistent.
- Mode validation treats an empty OPP table differently from a real frequency range failure.

## Test/Build Signals

- Build coverage verifies bridge callbacks, OPP APIs, and host/PHY declarations.
- Standalone tests should show one host registered, one bridge connector, and single-host power sequencing.
- Bonded tests should verify both hosts register, only the master bridge drives power/mode, both PHYs reset before PLL operations, both hosts power on/off, and synchronized panel commands reach both links.
- Mode validation should reject byte-clock frequencies outside populated OPP tables and reject invalid DSC slice geometry.
- Command tests should cover read commands, synchronized writes, no-op empty messages, DMA trigger waiting on the correct host, and rollback after prepare/power failures.

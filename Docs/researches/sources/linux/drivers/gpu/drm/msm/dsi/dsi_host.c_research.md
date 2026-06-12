# Research: sources/linux/drivers/gpu/drm/msm/dsi/dsi_host.c

## Purpose

`dsi_host.c` implements the MSM MIPI DSI host controller. It detects hardware revision, initializes clocks/regulators/MMIO/IRQ/workqueues, registers a MIPI DSI host, parses lane and TE Device Tree data, manages runtime and link clocks, programs video or command mode timing, handles DSC and wide-bus setup, performs command DMA TX/RX, services interrupts, powers the controller on/off, and supports snapshots and test patterns.

## Important APIs/Data Structures

- `struct msm_dsi_host` embeds `struct mipi_dsi_host` and stores platform/DRM devices, id, MMIO base/size, supplies, clocks, rates, config handler, completions, locks, error work, TX/RX buffers, mode, DSC config, attached DSI device parameters, lane mapping, C-PHY state, power state, enable state, and IRQ.
- Version/config entry points include `dsi_get_version()`, `dsi_get_config()`, `msm_dsi_host_init()`, `msm_dsi_host_register()`, and `msm_dsi_host_unregister()`.
- Clock APIs include v2/6G/v2.9 initialization, rate-setting, enable/disable, byte-clock calculation, and PHY clock request generation.
- Command APIs include `msm_dsi_host_xfer_prepare()`, `_restore()`, `_cmd_tx()`, `_cmd_rx()`, and `_cmd_xfer_commit()`.
- Power/mode APIs include `msm_dsi_host_power_on()`, `_power_off()`, `_enable()`, `_disable()`, `_set_display_mode()`, `_check_dsc()`, and `_get_mode_flags()`.

## Control Flow

Initialization parses the output endpoint for `data-lanes` and `qcom,te-source`, maps the `dsi_ctrl` resource, enables runtime PM, detects hardware revision under the interface clock, selects a config handler, identifies the DSI index from the configured MMIO bases, applies the generation-specific IO offset, acquires regulators and clocks, allocates RX storage, installs optional OPP data for the byte clock, requests a disabled IRQ, initializes completions/locks, and creates an ordered error workqueue.

MIPI DSI attach validates lane count, stores channel/lanes/format/mode flags/DSC pointer, validates RGB101010 support, and adds the platform component. Transfers require `power_on`, serialize with `cmd_mutex`, and delegate to the manager so bonded DSI commands can be synchronized. Prepare powers runtime PM, sets/enables link clocks, configures HS/LP command power mode, saves control state, enables command mode and DMA done interrupt; restore undoes those changes.

Power-on is serialized by `dev_mutex`. It computes byte-interface rate from PHY timing, enables optional SFPB arbitration, regulators, runtime PM, link clocks, and pinctrl state, then programs timing, software-resets the controller, and enables control registers using PHY shared timings. Enable selects video or command operation mode. Disable clears operation mode and resets the controller. Power-off disables control, pinctrl, clocks, runtime PM, regulators, and SFPB.

Command TX builds a MIPI DSI packet into the controller-specific DMA layout, checks BLLP length for video mode, triggers DMA through the manager, and waits for DMA completion. Command RX first sends maximum-return-packet-size commands, clears readback registers on newer 6G hardware, transmits the read request, copies readback registers into a scratch buffer over one or more passes, and decodes short or long responses.

Interrupt handling acknowledges the interrupt control register, schedules error recovery work for error bits, and completes video or DMA completions. Error work logs state, resets on MDP FIFO underflow, clears accumulated state, and re-enables error interrupts.

## Dependencies

The file depends on Linux clock, regulator, runtime PM, DMA, IRQ, workqueue, pinctrl, OPP, regmap, OF graph, and syscon APIs. DRM dependencies include MIPI DSI packet helpers, DSC helpers, OF helpers, MSM GEM/IOMMU allocation, MSM KMS, and display snapshots. It uses generated register headers `dsi.xml.h` and `sfpb.xml.h`, config declarations from `dsi_cfg.h`, and PHY definitions from `phy/dsi_phy.h`.

## Integration Points

- `dsi.c` calls host init/destroy/modeset/snapshot and provides platform lifecycle.
- `dsi_manager.c` sequences host power/enable/disable, bonded DSI command synchronization, PHY enable/disable, and bridge callbacks.
- `dsi_cfg.c` selects this file's version-specific callbacks through operation tables.
- The MIPI DSI core calls `dsi_host_attach()`, `dsi_host_detach()`, and `dsi_host_transfer()`.
- PHY drivers consume `msm_dsi_host_get_phy_clk_req()` and provide shared timings used by `dsi_ctrl_enable()`.
- MSM GEM/IOMMU paths back 6G command TX buffers, while v2 uses coherent DMA allocation.

## Risks

- Clock and PM ordering is delicate: command transfers temporarily enable link clocks while full power-on owns regulators, pinctrl, runtime PM, and controller state.
- Bonded DSI depends on the manager for synchronized command triggers; standalone host assumptions can break dual-link panels.
- DSC timing and wide-bus calculations modify horizontal active/total values and must match DPU output behavior.
- Command RX has hardware FIFO/register-size assumptions and special repeated-byte handling for multi-pass reads.
- `dsi_host_parse_lane_data()` supports only predefined lane-swap patterns, so unsupported DT lane maps fail probe.
- Error IRQ handling disables error interrupts until work completes; workqueue loss or reset failure can hide later errors.

## Test/Build Signals

- Build coverage checks generated register macros, config operation callbacks, MIPI DSI host ops, GEM buffer APIs, and DSC helpers.
- Probe tests should verify revision detection, config selection, id detection, regulator/clock acquisition, IRQ request, and endpoint lane parsing.
- Runtime tests should cover video and command mode, DSI v2 and 6G TX buffers, short and long reads, HS and LP command transfers, C-PHY and D-PHY rate calculations, standalone and bonded DSI, DSC slice validation, wide-bus DSC, runtime suspend/resume, and test pattern generation.
- Fault tests should exercise DMA timeout, video-done timeout, FIFO underflow reset, invalid lane maps, oversized command packets, and power-on rollback paths.

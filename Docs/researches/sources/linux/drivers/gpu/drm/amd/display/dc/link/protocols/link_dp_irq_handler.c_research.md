# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.c

## Purpose
`link_dp_irq_handler.c` implements DP HPD short-pulse handling. It reads IRQ-related DPCD status, detects link loss, handles PSR and Panel Replay errors, clears automated-test and USB4 tunneling IRQs, handles MST sideband readiness indications, and can retrain a lost link by cycling DPMS.

## Important APIs/Data Structures
Public APIs are `dp_parse_link_loss_status`, `dp_handle_link_loss`, `dp_read_hpd_rx_irq_data`, `dp_should_allow_hpd_rx_irq`, and `dp_handle_hpd_rx_irq`. Important data structures include `union hpd_irq_data`, `union lane_status`, `union lane_align_status_updated`, PSR/replay status unions, `struct dc_link`, `struct pipe_ctx`, and `struct dc_state`.

## Control Flow
`dp_read_hpd_rx_irq_data` reads either legacy DPCD 0x200 range fields or DP 1.4 ESI fields, copying only the relevant bytes into `union hpd_irq_data`. `dp_parse_link_loss_status` checks per-lane CR, channel EQ, symbol lock, interlane alignment, and receiver D0 power state before reporting link loss. `dp_handle_hpd_rx_irq` reads IRQ data, handles automated test requests first, skips if HPD IRQs are not allowed, handles PSR/replay errors, returns for MST message readiness, processes link loss, handles USB4 tunneling IRQ status, and reports downstream sink-count changes for SST branches. `dp_handle_link_loss` turns DPMS off on master pipes and back on, optionally restoring verified max settings first.

## Dependencies
The file includes `link_dp_irq_handler.h`, `link_dpcd.h`, `link_dp_training.h`, `link_dp_capability.h`, `link_edp_panel_control.h`, `link_dp_panel_replay.h`, DP trace, DPMS, `dm_helpers.h`, and `link_dp_dpia_bw.h`. It uses DPCD core reads/writes, DM DPCD helpers, replay/PSR control helpers, and DPIA bandwidth IRQ handling.

## Integration Points
This is the short-pulse HPD bridge between hardware/DM interrupt delivery and link maintenance. It integrates with automated compliance tests, MST sideband processing, PSR/replay recovery, USB4 tunnel bandwidth allocation, DPMS link retraining, and link-loss tracing.

## Risks
Ordering matters: automated test handling precedes normal HPD filtering, and PSR/replay handling can suppress normal link-loss behavior. Link-loss parsing depends on current link lane count and encoding. The replay code has retry loops and can defer re-enable until after normal IRQ processing. Tunneling IRQ handling must clear the ESI bit after processing to avoid repeated interrupts.

## Test/Build Signals
Build signals include availability of PSR/replay, DPCD, DPMS, and DPIA bandwidth symbols. Runtime signals include correct handling of automated test IRQs, MST UP/DOWN message readiness returns, link-loss retraining, PSR/replay error clear/re-enable behavior, and tunnel bandwidth status updates on USB4 links.

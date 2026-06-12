# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rpm.c

## Purpose

This file implements the CN10K RPM MAC operations used through the shared CGX/LMAC abstraction. It programs RPM and RPM2 registers for LMAC enablement, pause and priority flow control, PTP timestamping, statistics, FEC counters, internal loopback, MAC reset, RX disable, and X2P reset handling.

## Important APIs/Data Structures

- `rpm_mac_ops` and `rpm2_mac_ops` populate `struct mac_ops` callbacks for original RPM and CN10KB RPM2 hardware.
- `is_dev_rpm2()` selects RPM2 behavior based on the PCI device ID.
- `rpm_get_mac_ops()` returns the correct operations table for a discovered RPM device.
- Register helpers `rpm_read()` and `rpm_write()` wrap `cgx_read()` and `cgx_write()`.
- Public callbacks include `rpm_lmac_rx_tx_enable()`, `rpm_lmac_tx_enable()`, `rpm_enadis_rx()`, `rpm_lmac_internal_loopback()`, `rpm_lmac_ptp_config()`, `rpm_get_rx_stats()`, `rpm_get_tx_stats()`, `rpm_get_fec_stats()`, `rpm_stats_reset()`, `rpm_lmac_reset()`, `rpm_x2p_reset()`, and pause/PFC helpers.
- Flow-control helpers use LMAC state such as `rx_fc_pfvf_bmap`, hardware mode, and class masks to coordinate 802.3x pause and PFC programming.

## Control Flow

- CGX/RPM discovery obtains the `mac_ops` table from `rpm_get_mac_ops()` and invokes these callbacks through the generic MAC layer.
- Enable/disable paths validate the LMAC with `is_lmac_valid()`, read `RPMX_MTI_MAC100X_COMMAND_CONFIG`, set or clear RX/TX bits, and write the register back.
- Pause frame configuration clears or sets RX pause disable, pause-ignore, TX pause disable, backpressure override, channel masks, and quanta/threshold registers. RPM2 uses different backpressure and channel-mask registers than RPM.
- PFC configuration first merges requested classes with currently enabled classes, programs per-class quanta and thresholds, toggles RX/TX pause behavior, and updates the class mask in `RPMX_CMRX_PRT_CBFC_CTL` or `RPM2_CMRX_PRT_CBFC_CTL`.
- Statistics reads serialize access with `rpm->lock` because high halves of counters are latched into shared high-data registers after low reads.
- FEC stats branch on link FEC mode: BASE-R uses FCFEC lane counters and adds lane 1 for 50G; RS-FEC triggers capture and reads RS-FEC capture registers.
- PTP configuration toggles RX timestamp prepend, TX one-step support, one-step mode, and binary timestamp mode in MAC registers.
- X2P reset first disables RX on active LMACs, waits briefly, then asserts or deasserts `RPM_NIX0_RESET`.

## Dependencies

- `cgx.h` and `lmac_common.h` supply `rpm_t`, `struct mac_ops`, `struct lmac`, generic CGX read/write helpers, firmware-interface helpers, link/FEC state, and LMAC validation.
- `rpm.h` supplies the register offsets, bit definitions, device IDs, and function prototypes.
- Linux bitmap, mutex, bitfield, device logging, and sleep helpers are used through included CGX/common headers.

## Integration Points

- `rvu_cgx.c` reaches these routines only through `struct mac_ops`, so RPM behaves as a CGX-compatible MAC backend.
- `rvu_cgx_ptp_rx_cfg()` calls the `mac_enadis_ptp_config` callback implemented here to align RPM packet layout with NPC timestamp parsing.
- `rvu_cgx_cfg_pause_frm()` and `rvu_cgx_prio_flow_ctrl_cfg()` call pause/PFC callbacks implemented here after permission and conflict checks.
- `rvu_cgx_nix_cuml_stats()` and mailbox stats handlers combine RPM MAC counters with NIX counters for PF/VF-visible reporting.

## Risks

- RPM and RPM2 share many callbacks but use different register offsets for several control paths; using the wrong path can program unrelated CSRs.
- Statistics and FEC high-half latching require serialization. Removing `rpm->lock` could create mixed high/low counter reads across LMACs.
- PFC and 802.3x pause are mutually constrained by higher-level checks; direct use of callbacks without those checks can leave conflicting MAC state.
- `rpm_lmac_internal_loopback()` rejects LPC modes but returns success after logging. Callers should not interpret success as loopback being active for those modes.
- `rpm_x2p_reset()` disables RX before reset assertion and does not restore it on deassertion; higher layers must re-enable traffic deliberately.

## Test/Build Signals

- Build signal: the `mac_ops` initializers must match the callback names declared in `rpm.h` and expected by `cgx.h`.
- Runtime signal: mailbox start/stop, pause, PFC, stats, FEC, PTP, and loopback requests through `rvu_cgx.c` should reach the RPM callbacks without permission failures for mapped PFs.
- Counter signal: RX/TX stats should be stable across repeated reads and not show high/low tearing under concurrent collection.
- FEC signal: links with `OTX2_FEC_NONE` should return zero counters without touching FEC capture paths; BASE-R and RS-FEC links should populate the correct response fields.
- Reset signal: FLR paths that call `rvu_mac_reset()` should reset PFC CSRs and clear internal loopback for PF-requested resets.

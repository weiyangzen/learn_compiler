# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_switch.c

## Purpose

This file implements the AF-managed internal switch path for CGX-mapped PFs and VFs. It allocates NPC MCAM entries, installs default RX/TX forwarding rules, configures LBK links for intra-device forwarding, tears rules down, and delegates to representor mode when `rvu->rep_mode` is active.

## Important APIs/Data Structures

- `rvu_switch_enable_lbk_link()` enables or disables TL2 scheduling for the loopback channel used by switch TX rules.
- `rvu_switch_install_rx_rule()` installs or updates an RX default unicast rule for a PF/VF, with a selectable channel mask.
- `rvu_switch_install_tx_rule()` installs a TX DMAC rule that sends matching packets to `RVU_SWITCH_LBK_CHAN`.
- `rvu_switch_enable()` allocates contiguous MCAM entries and installs either normal switch rules or representor rules.
- `rvu_switch_disable()` reverts RX channel masks, disables LBK links, deletes flows, frees MCAM entries, and releases `entry2pcifunc`.
- `rvu_switch_update_rules()` reinstalls or toggles rules for a specific `pcifunc`.
- `struct rvu_switch` fields `start_entry`, `used_entries`, and `entry2pcifunc` maintain the MCAM allocation mapping.

## Control Flow

Enable flow allocates a contiguous MCAM range sized by the count of CGX-mapped PFs and VFs. In representor mode, the count is multiplied by four and setup is delegated to `rvu_rep_pf_init()` and `rvu_rep_install_mcam_rules()`. In normal mode, `rvu_switch_install_rules()` walks PFs and VFs, resolves the NIX block for each function, modifies RX default behavior to ignore channel matching, installs a TX DMAC-to-LBK rule, and records the `pcifunc` for each MCAM entry.

Disable flow skips normal RX/LBK reversion in representor mode, otherwise restores RX channel masking to `0xFFF` and disables LBK links for each CGX-mapped PF/VF. It then deletes the MCAM range, frees all MCAM entries through the mailbox handler, clears `used_entries`, and frees the entry map.

## Dependencies

- Includes `rvu.h` and uses RVU core helpers for PF/VF enumeration, NIX block selection, CGX mapping checks, and VF counts.
- Uses NPC mailbox handlers for MCAM allocation, flow installation, deletion, and free.
- Uses NIX TX scheduler helpers and `struct nix_hw` to enable loopback links.
- Calls representor helpers from `rvu_rep.c` when eswitch mode is active.

## Integration Points

- Integrates with AF attach/initialization paths that call rule update after a PF/VF NIX LF becomes initialized.
- NPC MCAM is the central hardware integration point for both RX default acceptance and TX loopback redirection.
- NIX scheduler programming supplies the LBK channel reachability needed by MCAM TX rules.
- Representor mode uses this file as the high-level allocator/lifecycle wrapper while replacing detailed rule programming.

## Risks

- Contiguous MCAM allocation failure prevents the internal switch from enabling at all.
- `free_req.all = 1` can be broad; correctness depends on the called handler scoping the request as intended.
- Rule installation skips uninitialized NIX LFs and relies on later `rvu_switch_update_rules()` calls, so missed updates leave functions disconnected.
- `entry2pcifunc` must stay aligned with MCAM entry order or update/disable paths will touch the wrong entries.
- LBK channel and block selection differ for NIX0/NIX1, so wrong `nix_blkaddr` propagation can misroute traffic.

## Test/Build Signals

- Build signal: normal AF switch code links against NPC, NIX, and representor helper declarations.
- Runtime signal: enabling switch mode allocates the expected MCAM count, PF/VF traffic switches locally through LBK, and disabling restores external RX behavior.
- Failure signal: "Unable to allocate MCAM entries", RX/TX rule install errors, or PF/VF traffic disappearing after attach are primary diagnostics.

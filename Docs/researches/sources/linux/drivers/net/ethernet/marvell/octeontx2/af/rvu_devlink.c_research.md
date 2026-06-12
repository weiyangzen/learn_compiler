# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_devlink.c

## Purpose

`rvu_devlink.c` implements Devlink integration for the OcteonTX2 RVU Admin Function. It registers a devlink instance, creates health reporters for NPA and NIX AF interrupt classes, exposes runtime driver parameters, and implements eswitch mode get/set operations. The health reporters convert hardware NPA/NIX interrupt status into devlink health reports and provide recovery hooks that re-enable the relevant interrupt masks after a report.

## Important APIs and Data Structures

- `rvu_register_dl(struct rvu *rvu)` allocates and registers the devlink instance, creates health reporters, and registers runtime devlink parameters.
- `rvu_unregister_dl(struct rvu *rvu)` unregisters parameters, destroys health reporters, and frees the devlink instance.
- `struct rvu_devlink` is the private devlink object tying `struct devlink` back to `struct rvu`, the devlink workqueue, and NPA/NIX reporter groups.
- NIX reporter state uses `struct rvu_nix_health_reporters` and `struct rvu_nix_event_ctx`.
- NPA reporter state uses `struct rvu_npa_health_reporters` and `struct rvu_npa_event_ctx`.
- `RVU_REPORTERS()` defines `devlink_health_reporter_ops` instances for each reporter name.
- Devlink parameters include `dwrr_mtu`, `npc_mcam_high_zone_percent`, `npc_def_rule_cntr`, `nix_maxlf`, optional CN20K `npc_defrag`, and optional exact-match `npc_exact_feature_disable`.
- `rvu_devlink_ops` provides `.eswitch_mode_get` and `.eswitch_mode_set`.

## Control Flow

Devlink registration starts with `devlink_alloc()`, stores private state in `struct rvu_devlink`, and saves it in `rvu->rvu_dl`. `rvu_health_reporters_create()` creates NPA reporters first, then NIX reporters. Each reporter group allocates its reporter container and event context, creates four health reporters for RVU, general, error, and RAS interrupt classes, creates the shared `rvu_devlink_wq`, initializes work items, and registers hardware IRQ handlers.

Each NPA/NIX interrupt handler reads the relevant interrupt status register, saves the value in the event context, clears the interrupt, disables that interrupt class via W1C, and queues the corresponding work item. The work item calls `devlink_health_report()` with the saved context. The reporter dump callback either formats the provided context or the latest saved context, decoding important interrupt bits into human-readable strings. The recover callback re-enables the interrupt mask when the saved event register was nonzero.

NPA and NIX interrupt registration read the block-specific AF interrupt vector offset register, register IRQ handlers with `rvu_common_request_irq()`, and enable interrupt masks with W1S. Destroy paths destroy the reporters, unregister interrupts, and free the event contexts and reporter containers.

Parameter registration happens after health reporters are created. Generic AF parameters are registered for all devices. CN20K adds `npc_defrag`. Exact-match disable is registered only when `rvu_npc_exact_has_match_table()` reports a match table. Failure unwind unregisters already registered parameter groups, destroys health reporters, and frees the devlink instance.

Eswitch mode get returns the current `rvu->rswitch.mode` unless representor mode is active. Eswitch mode set accepts legacy and switchdev, updates the stored mode, and calls `rvu_switch_enable()` or `rvu_switch_disable()` when the mode changes.

## Dependencies

The file depends on Linux devlink health and parameter APIs, IRQ APIs, PCI MSI-X vector lookup, workqueues, bitfield helpers, and netlink extack reporting. It includes RVU core headers, register definitions, hardware structures, NPC exact-match/hash headers, and CN20K NPC support. External dependencies include `rvu_read64()`, `rvu_write64()`, `rvu_get_blkaddr()`, `get_nix_hw()`, `rvu_rsrc_free_count()`, `convert_bytes_to_dwrr_mtu()`, `convert_dwrr_mtu_to_bytes()`, `nix_get_dwrr_mtu_reg()`, `npc_config_cntr_default_entries()`, `rvu_get_nixlf_count()`, `npc_mcam_rsrcs_deinit()`, `npc_mcam_rsrcs_init()`, `npc_cn20k_defrag()`, exact-match feature helpers, and switchdev helper functions.

## Integration Points

This file is the bridge from the RVU AF driver to userspace devlink tooling. Health reporters expose NPA/NIX AF interrupt failures through `devlink health`, while runtime parameters expose controlled tuning and one-shot actions. The DWRR MTU parameter programs NIX transmit scheduler registers and refuses changes when NIX LFs are active. MCAM high-zone and NIX max-LF parameters integrate with NPC MCAM resource sizing and must run before entries are assigned. Default-rule counter, exact-match disable, and CN20K defrag integrate with NPC policy/resource code. Eswitch mode integrates with RVU switchdev support through `rvu_switch_enable()` and `rvu_switch_disable()`.

## Risks

- NPA and NIX reporter registration create a workqueue in each group and store it in the same `rvu_dl->devlink_wq` field. This means later creation overwrites the pointer and makes lifetime management subtle.
- Error handling in reporter creation returns immediately on partial failures without consistently freeing earlier allocations/reporters in the local function; top-level unwind calls destroy helpers, but the destroy helpers assume reporter containers are valid and certain reporter pointers exist.
- Interrupt handlers disable masks before queueing health work. Recovery must be invoked to re-enable the specific interrupt class, or future events remain masked.
- `rvu_nix_af_rvu_ras_handler()` reads `NIX_AF_ERR_INT` into the RAS context while clearing `NIX_AF_RAS`, which is worth scrutiny because other NIX RAS paths use the RAS register.
- Devlink parameter validators rely on resource-free checks. Bypassing or racing allocations around these checks could resize MCAM/NIX resources while active users exist.
- `nix_maxlf` validation reads both `BLKADDR_NIX0` and `BLKADDR_NIX1`; platforms without NIX1 need those register reads to be safe under the wider RVU register access model.
- The health event context is shared per reporter group. Concurrent interrupts of different classes update different fields, but repeated events of the same class can overwrite the saved value before userspace dumps it.

## Test and Build Signals

Build signals include successful compilation against the kernel devlink API, available NPA/NIX register macros, and valid parameter callback signatures. Runtime signals include successful `devlink_register()`, visible devlink params, successful health reporter creation for all NPA/NIX classes, proper IRQ registration without vector-offset warnings, health reports after injected NPA/NIX interrupts, and recover callbacks re-enabling masks. Parameter validation should be tested for supported and unsupported silicon, active versus inactive NIXLF/MCAM resources, invalid MTU values, CN20K-only defrag, exact-match disable before and after configuration, `nix_maxlf` upper bounds, and eswitch mode transitions between legacy and switchdev.

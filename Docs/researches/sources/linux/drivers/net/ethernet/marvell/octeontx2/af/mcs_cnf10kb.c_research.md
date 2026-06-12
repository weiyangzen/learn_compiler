# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/mcs_cnf10kb.c

## Purpose

`mcs_cnf10kb.c` provides the CNF10K-B hardware-specific implementation of the MCS operations table. It supplies CNF10K-B resource limits, parser defaults, flow/SecY/SC/SA register layouts, forced-clock handling for stats, and CNF10K-B BBE/PAB/PN interrupt interpretation.

## Important APIs and Data Structures

- `cnf10kb_mcs_ops` is the `struct mcs_ops` instance returned by `cnf10kb_get_mac_ops()`.
- `cnf10kb_mcs_set_hw_capabilities()` advertises 64 flow/SecY/SC entries, 128 SA entries, four LMACs per block, seven MCS blocks, one X2P interface, and the CNF10K-B interrupt vector.
- `cnf10kb_mcs_parser_cfg()` programs custom VLAN CTag/STag parser entries and enables custom tags plus SecTAG parsing.
- `cnf10kb_mcs_flowid_secy_map()`, `cnf10kb_mcs_tx_sa_mem_map_write()`, and `cnf10kb_mcs_rx_sa_mem_map_write()` encode CNF10K-B memory formats.
- `mcs_set_force_clk_en()` toggles `MCSX_MIL_GLOBAL` force-clock enable and waits for IP stats readiness.
- `cnf10kb_mcs_tx_pn_thresh_reached_handler()`, `cnf10kb_mcs_tx_pn_wrapped_handler()`, `cnf10kb_mcs_bbe_intr_handler()`, and `cnf10kb_mcs_pab_intr_handler()` translate hardware interrupt state into `struct mcs_intr_event` notifications.

## Control Flow

- During `mcs_probe()`, non-CN10K-B devices receive `cnf10kb_mcs_ops`, then probe calls the capability and parser callbacks from this file.
- Flow-to-SecY mapping writes RX directly to `CPM_RX_SECY_MAP`; TX writes SCI to map memory 0, combines SecY/control/SC fields in memory 1, then stores it.
- TX SA map programming writes two 7-bit SA indexes, toggles a global auto-rekey bit for the SC, writes SA validity bits, and writes the active SA state.
- PN threshold handling scans allocated TX SC bitmap entries, checks auto-rekey enable, detects changed `tx_sa_active` status, determines the expired SA, maps it back to PCIFUNC, and enqueues a notification.
- BBE/PAB handlers filter interrupt bits, select a PF owner from `mcs->pf_map[0]`, derive the lmac ID, and enqueue fatal overflow notifications.

## Dependencies

- Includes `mcs.h` for structures, ops definitions, interrupt constants, and API declarations.
- Includes `mcs_reg.h` for CNF10K-B-aware register offsets.
- Depends on `mcs_add_intr_wq_entry()` implemented in `mcs_rvu_if.c` for PF/VF notification.
- Uses kernel time helpers such as `jiffies`, `usecs_to_jiffies()`, and `time_after()` through included driver headers.

## Integration Points

- `mcs.c` calls `cnf10kb_get_mac_ops()` in probe and dispatches CNF10K-B BBE/PAB interrupts through the ops table.
- `mcs_ip_intr_handler()` directly calls the CNF10K-B TX PN handlers when `mcs->hw->mcs_blks > 1`.
- `mcs_rvu_if.c` stats handlers call `mcs_set_force_clk_en()` around stats reads when the hardware has multiple MCS blocks.
- RVU mailbox write handlers indirectly call the mapping callbacks through `mcs->mcs_ops`.

## Risks

- `mcs_set_force_clk_en()` logs timeout but still returns 0, so callers cannot distinguish failed forced-clock readiness from success.
- `cnf10kb_mcs_tx_pn_thresh_reached_handler()` compares current SA active state against `mcs->tx_sa_active` but does not update the shadow after reporting, which may produce repeated notifications until another mailbox write updates it.
- BBE handler classifies data versus policy FIFO overflow using the whole `intr & 0xFULL` value inside a per-bit loop, so mixed lower/upper interrupts can all be reported as data FIFO events.
- Interrupt notifications use `mcs->pf_map[0]` for fatal BBE/PAB events, so only the most recently configured PF-level interrupt owner may receive them.
- The field widths differ from CN10K-B; any caller that assumes 8-bit SA/SC/SecY IDs would overprogram CNF10K-B hardware.

## Test and Build Signals

- Compile signals are successful resolution of every `cnf10kb_*` function declared in `mcs.h` and clean initialization of `cnf10kb_mcs_ops`.
- Hardware tests should verify advertised resource sizes, VLAN custom tag parsing, TX/RX SA map programming, flow-to-SecY mapping, and forced-clock stats reads on CNF10K-B.
- Interrupt tests should exercise TX PN threshold/wrap, BBE overflow, and PAB overflow paths and confirm the mailbox notification payload has the expected MCS ID, LMAC ID, SA ID, PCIFUNC, and interrupt mask.

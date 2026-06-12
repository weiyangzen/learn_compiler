# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/mcs.c

## Purpose

`mcs.c` is the generic Marvell MCS PCI driver implementation for CN10K/CNF10K MACsec hardware. It owns device probe/remove, MMIO setup, hardware capability selection, global initialization, statistics access, resource bitmap management, flow/SecY/SC/SA register programming, default bypass installation, port configuration, channel mapping, X2P calibration, and the top-level interrupt service routine.

## Important APIs and Data Structures

- `mcs_driver` registers the PCI driver with `probe`/`remove` callbacks for `PCI_DEVID_CN10K_MCS`.
- `mcs_get_pdata()`, `mcs_get_blkcnt()`, and `is_mcs_bypass()` expose the global `mcs_list` to the RVU side.
- Statistics APIs include `mcs_get_*_stats()`, `mcs_clear_stats()`, and `mcs_clear_all_stats()`.
- Resource APIs include `mcs_alloc_rsrc()`, `mcs_free_rsrc()`, `mcs_alloc_all_rsrc()`, `mcs_free_all_rsrc()`, `mcs_alloc_ctrlpktrule()`, and `mcs_free_ctrlpktrule()`.
- Programming APIs include `mcs_flowid_entry_write()`, `mcs_secy_plcy_write()`, `mcs_rx_sc_cam_write()`, `mcs_sa_plcy_write()`, `mcs_pn_table_write()`, `mcs_pn_threshold_set()`, `mcs_set_port_cfg()`, `mcs_set_lmac_mode()`, and `mcs_set_lmac_channels()`.
- `cn10kb_mcs_ops` supplies the CN10K-B implementation of the `struct mcs_ops` callbacks declared in `mcs.h`.

## Control Flow

- `mcs_probe()` allocates `struct mcs`/`struct hwinfo`, enables PCI, maps BAR0, chooses CN10K-B or CNF10K-B ops by subsystem ID, sets capabilities, disables external bypass, clears stats, calibrates X2P, computes `mcs_id`, allocates TX/RX resource maps, initializes ports, programs parser defaults, registers interrupts, adds the device to `mcs_list`, and initializes the stats mutex.
- `mcs_remove()` returns the hardware to external bypass, frees the interrupt/vector state, releases PCI regions, disables the device, and clears driver data.
- `mcs_ip_intr_handler()` disables the IP interrupt, reads the top interrupt summary, dispatches CPM RX/TX PN and misc events, dispatches BBE/PAB events through `mcs_ops`, clears sub-block interrupts, then clears and re-enables the IP interrupt.
- Resource allocation is bitmap based. `mcs_alloc_struct_mem()` creates per-direction PF ownership maps and `rsrc_bmap` instances, while free paths disable corresponding hardware entries or clear policy state.
- `mcs_install_flowid_bypass_entry()` reserves the last flow ID and SecY entry for default bypass, writes RX/TX masks and policies, maps flow IDs to SecY, and enables the bypass TCAM entries.

## Dependencies

- Includes `mcs.h` for device structures, public prototypes, interrupt constants, and ops definitions.
- Includes `mcs_reg.h` for every hardware register offset macro.
- Uses Linux PCI/MSI-X, IRQ, device-managed allocation, bitmap, delay, mutex, and MMIO helpers.
- Calls RVU helpers visible through included headers, notably `rvu_alloc_bitmap()`, `rvu_alloc_rsrc()`, and `rvu_free_rsrc()`.
- Calls CNF10K-B ops through `cnf10kb_get_mac_ops()` when the device is not the CN10K-B subsystem.

## Integration Points

- `mcs_rvu_if.c` calls most exported MCS APIs from mailbox handlers and initializes `mcs->rvu`, PF/VF interrupt masks, and the interrupt workqueue.
- `mcs_cnf10kb.c` provides the alternative `struct mcs_ops` implementation used by `mcs_probe()`.
- `mcs_reg.h` encodes the CN10K-B versus CNF10K-B register-layout split used by this file through `mcs->hw->mcs_blks`.
- The interrupt path integrates with `mcs_add_intr_wq_entry()` in `mcs_rvu_if.c` to notify PF/VF clients asynchronously.
- Hardware resource ownership is tracked by PCIFUNC values, which RVU mailbox handlers pass into allocation/free calls.

## Risks

- `mcs_alloc_all_rsrc()` returns immediately on partial allocation failures without rolling back resources already allocated in the same call.
- Several loops over SC resources use `map->secy.max` instead of `map->sc.max`; this is harmless only while SecY and SC counts match.
- `mcs_ena_dis_sc_cam_entry()` and `mcs_ena_dis_flowid_entry()` use `BIT_ULL(sc_id)` or `BIT_ULL(flow_id)` even when selecting a second enable register for IDs greater than 63, relying on shift behavior that can be invalid for 64+ IDs.
- `mcs_free_rsrc()` indexes `pf_map[rsrc_id]` before validating `rsrc_id` against the bitmap bounds.
- `mcs_alloc_struct_mem()` does not unwind previously allocated bitmaps on later allocation failures, though device-managed object allocation limits leaked lifetime to device detach.
- Register offset macros require a local variable named `mcs`; this works here but is fragile for future call sites.

## Test and Build Signals

- This file should build as part of the OcteonTX2 AF driver; useful compile signals include the PCI driver object, the `mcs_driver` symbol, and no warnings from statement-expression register macros.
- Runtime validation needs CN10K-B/CNF10K-B hardware or an equivalent MMIO test harness because behavior is almost entirely register-driven.
- Important runtime signals are successful PCI probe, X2P calibration completion, default bypass entry installation, interrupt vector registration, and stable stats reads under `stats_lock`.
- Resource tests should cover allocation exhaustion, PF/VF ownership checks, all-resource free on FLR, control-packet rule allocation/free, and failure recovery from partial `mcs_alloc_all_rsrc()` allocation.

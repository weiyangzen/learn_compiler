# Research: sources/linux/drivers/edac/x38_edac.c

## Purpose
`x38_edac.c` is the EDAC PCI driver for Intel X38 memory hub controllers. It maps the chipset’s MCHBAR MMIO window, derives csrow capacity from DRAM rank boundary registers, polls ECC status through `edac_check`, and translates controller ECC log bits into corrected and uncorrected EDAC events.

## Important APIs/Data Structures
- `struct x38_error_info` snapshots `ERRSTS` and per-channel `ECCERRLOG` values for one polling cycle.
- `x38_map_mchbar()` locates and maps the controller’s MMIO register block from PCI config space.
- `x38_get_drbs()`, `x38_is_stacked()`, and `drb_to_nr_pages()` derive memory population and per-rank sizes from the channel DRAM rank boundary registers and `TOM`.
- `x38_get_and_clear_error_info()` performs the non-atomic multi-register capture and acknowledge sequence for ECC status.
- `x38_process_error_info()` classifies CE versus UE and calls `edac_mc_handle_error()`.
- `x38_check()` is the periodic polling callback assigned to `mci->edac_check`.

## Control Flow
- `x38_init()` initializes EDAC opstate, registers the PCI driver, and contains a fallback path that manually locates and probes the X38 host bridge if the ordinary PCI core path did not produce `mci_pdev`.
- `x38_init_one()` enables the PCI device and delegates to `x38_probe1()`.
- `x38_probe1()` maps MCHBAR, reads rank-boundary registers, determines single- versus dual-channel mode, allocates an EDAC controller with chip-select and channel layers, and stores the mapped MMIO window in `mci->pvt_info`.
- It then populates each csrow’s DIMM descriptors based on DRB deltas, clears any stale error state, and registers the controller with EDAC using `edac_mc_add_mc()`.
- During runtime polling, `x38_check()` calls `x38_get_and_clear_error_info()` and `x38_process_error_info()`.
- `x38_get_and_clear_error_info()` handles a notable race: if CE status changes to UE between two `ERRSTS` reads, it rereads the ECC logs and treats the event as “UE overwrote CE”.
- `x38_remove_one()` removes the MC from EDAC, unmaps MCHBAR, and frees the controller object; `x38_exit()` unregisters the PCI driver and handles the manual-probe fallback cleanup case.

## Dependencies
- Uses PCI config space and MMIO helpers, including `ioremap()` and `lo_hi_readq()` for 64-bit non-atomic register reads.
- Depends on the EDAC core for polling registration and error reporting.
- The driver is tightly bound to Intel X38 host-bridge register definitions and rank-boundary semantics.

## Integration Points
- Registered as a PCI driver through `x38_driver` and `MODULE_DEVICE_TABLE(pci, x38_pci_tbl)`.
- Integrates with EDAC in polling mode by assigning `mci->edac_check = x38_check`.
- Uses the global `edac_op_state` module parameter to fit EDAC’s poll/NMI model, though this particular driver’s runtime logic is polling-based.

## Risks
- Error capture is explicitly racy because the hardware does not provide an atomic multi-register snapshot. The file mitigates this, but can still only approximate concurrent CE/UE transitions.
- DIMM descriptors use `DEV_UNKNOWN` and `EDAC_UNKNOWN`, so the driver reports capacity and error location better than detailed DIMM electrical characteristics.
- The fallback init path that manually calls `x38_init_one()` and later `x38_remove_one()` is unusual and increases lifecycle complexity.
- Single versus dual channel mode affects layer sizing and error interpretation; incorrect CAPID decoding would skew all subsequent reports.

## Test/Build Signals
- Build-time signals include the PCI ID table, module init/exit hooks, and the `edac_op_state` parameter declaration.
- Runtime probe success depends on MCHBAR being accessible and mappable, successful DRB parsing, and `edac_mc_add_mc()`.
- The main runtime signal is periodic EDAC polling via `x38_check()`, not interrupt delivery.
- The explicit “UE overwrote CE” report path is a useful observability clue when testing high-error-rate scenarios.

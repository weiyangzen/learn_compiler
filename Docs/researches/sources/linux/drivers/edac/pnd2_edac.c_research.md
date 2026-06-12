# Research: sources/linux/drivers/edac/pnd2_edac.c

## Purpose
- Implements EDAC support for Intel Pondicherry2 memory controllers used on Apollo Lake and Denverton SoCs.
- Decodes machine-check memory errors by translating system physical addresses into channel/DIMM/rank/bank/row/column coordinates using platform-specific register maps.
- Registers a single EDAC memory controller and an MCE decode notifier, with optional debugfs-assisted address-decode testing.

## Important APIs/Data Structures
- `enum type` and `struct dunit_ops`: abstract the differences between Apollo Lake (`APL`) and Denverton (`DNV`) register access, geometry discovery, ECC checks, and PMI-to-memory translation.
- `struct dram_addr`: normalized decoded location tuple used in final EDAC reports.
- `struct pnd2_pvt`: stores DIMM geometry indices and top-of-low/high-memory values for the registered controller.
- Region objects `mot`, `as0`, `as1`, and `as2`: model overlapping symmetric/asymmetric address regions.
- Register readers `apl_rd_reg()` and `dnv_rd_reg()`: access hidden sideband or MMIO-backed configuration registers depending on platform.
- Address-decode core: `sys2pmi()`, `apl_pmi2mem()`, `dnv_pmi2mem()`, and `get_memory_error_data()`.
- Error path: `pnd2_mce_check_error()` and `pnd2_mce_output_error()`.

## Control Flow
- Module init refuses to load when GHES already owns EDAC, another EDAC owner is active, the system is virtualized, or the CPU family does not match `pnd2_cpuids`.
- The matching CPU entry supplies `ops`, which selects the entire platform-specific decode backend.
- `pnd2_probe()` calls `get_registers()`:
  - Reads common top-of-memory and slice/channel hash registers.
  - Builds region descriptors for MOT and asymmetric regions.
  - Loads D-unit registers needed for DIMM presence, ECC enablement, and address-map decoding.
- `pnd2_register_mci()` checks that ECC is active, allocates a channel/slot layered `mem_ctl_info`, populates DIMM metadata via `ops->get_dimm_config()`, and registers the MC.
- After registration, init attaches `pnd2_mce_dec` to the MCE decode chain and optionally creates debugfs helpers.
- Runtime MCE handling:
  - `pnd2_mce_check_error()` filters for memory-controller-originated MCEs and logs raw machine-check context.
  - `pnd2_mce_output_error()` classifies the event severity, validates address presence, decodes the physical address into `struct dram_addr`, formats a detailed message, and reports through `edac_mc_handle_error()`.
- `sys2pmi()` performs the first-stage system-address decode by removing the MMIO hole, choosing symmetric versus asymmetric/MOT routing rules, resolving slice/channel interleave, and squeezing out hashed selector bits.
- `apl_pmi2mem()` and `dnv_pmi2mem()` then map the platform memory-interface address into rank/bank/row/column according to discovered geometry.
- Exit removes debugfs, unregisters the MCE notifier, and deletes the EDAC controller.

## Dependencies
- Depends on x86 MCE infrastructure, CPU-family matching, PCI access, and platform P2SB support.
- Uses `pnd2_edac.h` register-layout definitions extensively.
- Integrates with EDAC debugfs when `CONFIG_EDAC_DEBUG` is enabled.

## Integration Points
- CPU match table routes Intel Atom Goldmont to Apollo Lake ops and Goldmont-D to Denverton ops.
- EDAC integration uses both the MC subsystem and the MCE notifier chain; the driver is inactive unless it can own that decode path.
- Debugfs file `pnd2_debug_addr` exercises decode logic without requiring real ECC faults.

## Risks
- The address-decode logic is complex and stateful; subtle errors in region construction, hash masks, or selector-bit removal would silently misattribute failing DIMMs.
- Hardware access on Apollo Lake temporarily unhides the P2SB device and polls a busy bit, which is timing-sensitive and platform-coupled.
- Many globals (`ops`, `pnd2_mci`, region state, masks, selectors) assume a single controller topology for the whole system.
- Error classification trusts MCE bit layouts and address validity; malformed or partially logged MCEs degrade to generic reports.

## Test/Build Signals
- `CONFIG_EDAC_DEBUG` enables an explicit debugfs decode exerciser and result blob, which is the clearest built-in validation hook.
- Successful init requires passing several ownership guards (`ghes_get_devices()`, `edac_get_owner()`, CPU match, ECC-active checks).
- Runtime validation is primarily through decoded MCE handling rather than interrupt or polling callbacks.

# Research: sources/linux/drivers/edac/ti_edac.c

## Purpose
`ti_edac.c` implements EDAC support for Texas Instruments EMIF DDR controllers with ECC. It is a compact platform driver that identifies the controller type from device tree, derives DIMM geometry from `EMIF_SDRAM_CONFIG`, listens for single-bit, double-bit, and write ECC errors via one interrupt, and reports them to the EDAC core.

## Important APIs/Data Structures
- `struct ti_edac` stores the mapped EMIF register window used by the interrupt handler and setup logic.
- `ti_edac_readl()` / `ti_edac_writel()` wrap relaxed MMIO access to EMIF registers.
- `ti_edac_isr()` is the main runtime error path; it reads `EMIF_IRQ_STATUS`, captures address/count registers, clears counters/status, and emits EDAC events.
- `ti_edac_setup_dimm()` interprets controller-specific SDRAM configuration bits for DRA7 and Keystone/K2 layouts and fills the single `dimm_info`.
- `ti_edac_of_match[]` selects between `EMIF_TYPE_DRA7` and `EMIF_TYPE_K2`.
- `_emif_get_id()` scans matching DT nodes and derives a stable controller index based on translated physical addresses.

## Control Flow
- `ti_edac_probe()` matches the platform device, maps its MMIO resource, computes an EMIF ID with `_emif_get_id()`, allocates a one-layer EDAC controller, and stores the mapped register base in private state.
- It sets controller capabilities, names, and memory type caps, then calls `ti_edac_setup_dimm()` to compute page count, width, DIMM type, DDR generation, and ECC mode from hardware registers.
- It obtains the single error IRQ with `platform_get_irq()`, registers `ti_edac_isr()` via `devm_request_irq()`, and then calls `edac_mc_add_mc()` to register with the EDAC core.
- After registration it configures the controller to interrupt on every 1-bit ECC event and enables the CE/UE/write-ECC interrupt mask.
- At runtime, `ti_edac_isr()` handles CE, UE, and write-path ECC conditions independently, using controller-provided addresses for 1-bit and 2-bit paths and synthetic zero addresses for write-ECC reports.
- `ti_edac_remove()` simply unregisters the MC and frees the EDAC object.

## Dependencies
- Uses platform-device, OF match, and OF address translation APIs to identify and index controller instances.
- Relies on EDAC core allocation/reporting APIs and standard DIMM descriptors.
- Depends on TI EMIF register definitions for two SoC families whose SDRAM geometry fields differ slightly.

## Integration Points
- Registered through `module_platform_driver(ti_edac_driver)` with compatibility strings `ti,emif-keystone` and `ti,emif-dra7xx`.
- Delivers all runtime error information through `edac_mc_handle_error()`.
- The controller index derived by `_emif_get_id()` ensures multiple EMIF instances can coexist cleanly in EDAC.

## Risks
- DIMM geometry calculation is register-layout-specific and branches by SoC family; a new EMIF variant with different field encodings would need explicit support.
- Memory size is computed with `1 << bits`, so correctness depends on the derived `bits` value remaining within sane limits for the platform.
- The driver assumes a single csrow/channel model, which is appropriate for this controller abstraction but intentionally coarse.
- Write ECC errors are reported without a physical address, so diagnosis is weaker than CE/UE paths.

## Test/Build Signals
- Build-time signals include the OF match table and `module_platform_driver()`.
- Runtime probe success depends on MMIO mapping, IRQ acquisition, successful `edac_mc_add_mc()`, and an ECC-enabled controller state detected through `EMIF_ECC_CTRL`.
- Interrupt behavior is directly testable by observing CE threshold programming (`EMIF_1B_ECC_ERR_THRSH`) and subsequent EDAC reports.

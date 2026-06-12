# Research: sources/linux/drivers/edac/amd76x_edac.c

## Purpose

This file implements a legacy PCI EDAC driver for AMD 76x chipsets. It discovers the memory controller through PCI IDs, reads ECC status/configuration registers from the host bridge, models chip-select rows, and reports correctable and uncorrectable memory errors through the EDAC memory-controller framework.

## Important APIs/Data Structures

- `struct amd76x_error_info`: currently just caches the `ECC_MODE_STATUS` register.
- `enum amd76x_chips` and `struct amd76x_dev_info`: identify controller variants and their display names.
- Global `amd76x_pci`: optional generic EDAC PCI control object.
- Core functions:
- `amd76x_get_error_info()` reads and clears CE/UE status bits.
- `amd76x_process_error_info()` interprets status bits and reports EDAC events.
- `amd76x_init_csrows()` reads memory-base registers and initializes `csrow_info`/`dimm_info`.
- `amd76x_probe1()` builds and registers the `mem_ctl_info`.
- Uses EDAC APIs `edac_mc_alloc()`, `edac_mc_add_mc()`, `edac_mc_handle_error()`, `edac_pci_create_generic_ctl()`.

## Control Flow

- Module init calls `opstate_init()` and registers the PCI driver.
- PCI probe dispatches to `amd76x_probe1()` using the matched device type.
- `amd76x_probe1()`:
- reads the ECC mode/status register to determine EDAC mode,
- allocates an EDAC MC with 8 chip-select rows and one channel,
- fills capability flags and controller identity,
- initializes csrows by reading the chipset base/mask registers,
- clears any stale error status,
- registers the MC with EDAC core,
- optionally creates a generic EDAC PCI control object.
- Runtime polling uses `amd76x_check()`, which fetches status and passes it to `amd76x_process_error_info()`.
- Error processing maps the reported row from `ECC_MODE_STATUS` into `mci->csrows[row]` and emits either corrected or uncorrected events.
- Remove tears down the generic PCI control object, deregisters the EDAC MC, and frees the `mem_ctl_info`.

## Dependencies

- Compile-time: `PCI && X86_32`, EDAC core, legacy PCI config helpers.
- Runtime: matching AMD PCI host-bridge device IDs and accessible PCI configuration registers.
- Uses the EDAC memory-controller framework plus generic EDAC PCI reporting.

## Integration Points

- Matches AMD 761 and 762 PCI IDs through `amd76x_pci_tbl`.
- Integrates with EDAC polling opstate via `opstate_init()` and `mci->edac_check`.
- Reports coarse DIMM topology from chipset registers into EDAC’s `csrows` model.

## Risks

- This is legacy code with narrow platform scope and 32-bit-only build support.
- Error-location detail is limited: the driver reports by csrow and first page, but does not provide richer row/column/syndrome metadata.
- The code assumes a single instance of this controller type and hardcodes EDAC instance ID 0.
- The topology derivation depends on legacy register interpretation; mistakes there would surface as wrong page ranges rather than obvious failures.

## Test/Build Signals

- Built when `CONFIG_EDAC_AMD76X` is enabled.
- `MODULE_DEVICE_TABLE(pci, ...)` exposes the supported PCI devices directly.
- The `edac_op_state` module parameter is documented for polling versus NMI mode, although the main runtime path here is polling through `amd76x_check()`.
- No test harness is present in the file; practical validation would require real hardware or PCI-level fault observation.

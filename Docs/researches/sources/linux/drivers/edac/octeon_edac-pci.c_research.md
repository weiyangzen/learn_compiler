# Research: sources/linux/drivers/edac/octeon_edac-pci.c

## Purpose
- Provides EDAC monitoring for the Cavium Octeon PCI controller by polling PCI status bits exposed through the NPI block.

## Important APIs/Data Structures
- `octeon_pci_poll()`: reads `CVMX_NPI_PCI_CFG01`, classifies parity and non-parity errors, clears the corresponding sticky bits, and reports them through EDAC PCI helpers.
- `edac_pci_ctl_info`: allocated in probe and used as the EDAC-facing representation of the controller.

## Control Flow
- `octeon_pci_probe()` allocates `edac_pci_ctl_info`, fills device/module names, sets `edac_check = octeon_pci_poll`, and registers the controller with `edac_pci_add_device()`.
- Polling checks the standard PCI error flags in `cfg01`:
  - `dpe` becomes a parity-error event via `edac_pci_handle_pe()`.
  - `sse`, `rma`, `rta`, `sta`, and `mdpe` become non-parity events via `edac_pci_handle_npe()`.
  - Each detected bit is written back as `1` to clear the latched state.
- Remove unregisters the EDAC PCI device and frees its control structure.

## Dependencies
- Depends on Octeon PCI/NPI CSR definitions from `<asm/octeon/cvmx.h>`, `<asm/octeon/cvmx-npi-defs.h>`, and `<asm/octeon/cvmx-pci-defs.h>`.
- Uses the EDAC PCI core for registration and event counting.

## Integration Points
- Exposes platform driver `"octeon_pci_edac"`.
- Integrates only in poll mode; there is no interrupt path in this file.
- Bridges low-level Octeon NPI PCI status directly into the generic EDAC PCI parity/non-parity accounting model.

## Risks
- Only status bits in one config register are examined; richer PCI context such as failing address or requester is not surfaced.
- Probe initializes `res = 0` and returns that on failure after cleanup, so some add-device failures may not propagate a distinct negative errno.
- Continuous polling is required for visibility because the driver does not configure hardware interrupts.

## Test/Build Signals
- Success is mainly `edac_pci_add_device()` registration and subsequent EDAC poll activity.
- No dedicated injection or debugfs interface is present.
- Runtime validation can be observed through EDAC PCI counters and the fact that sticky bits get cleared on each detected event.

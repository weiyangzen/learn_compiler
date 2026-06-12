# Research: sources/linux/drivers/fpga/altera-cvp.c

## Purpose
- Implements an FPGA manager for Altera/Intel FPGA Configuration via Protocol over PCIe.
- Loads binary RBF firmware through CvP registers using either BAR-backed memory writes or PCI configuration-space writes.

## Important APIs/Data Structures
- `struct altera_cvp_conf` stores the PCI device, mapped BAR, write method, VSEC offset, block counters, clock ratio, and selected CvP version operations.
- `struct cvp_priv` abstracts version-specific behavior for clock switching, state clearing, credit waiting, block size, and timeouts.
- `altera_cvp_ops` provides FPGA manager callbacks for state, write initialization, streaming writes, and completion.
- Driver attributes expose `chkcfg` to optionally poll configuration-error status during transfer.

## Control Flow
- Probe finds the Altera vendor-specific extended capability, verifies CvP enablement, enables PCI memory access, requests BAR0, maps it if possible, selects v1 or v2 behavior, and registers an FPGA manager.
- Write initialization rejects partial reconfiguration, chooses clock ratio from image flags, verifies CvP mode, tears down stale transfers, switches clocks/state, sets `CVP_CONFIG`, waits for ready, then sets `START_XFER`.
- The write path sends 32-bit words in version-sized blocks, optionally waits for v2 credits, writes trailing partial words, and optionally checks configuration-error status.
- Completion tears down transfer bits, checks latched CvP errors, clears CvP/HIP clock mode, and waits for user mode and PLD clock status.
- Remove unregisters the FPGA manager, unmaps/releases BAR0, and clears PCI memory enable.

## Dependencies
- Depends on PCI config-space access, PCI VSEC discovery, optional BAR MMIO mapping, FPGA manager core, delay helpers, and Altera PCI vendor IDs.
- Consumes hardware-specific CvP VSEC register layout, status bits, credit semantics, and timing requirements.

## Integration Points
- Provides a named FPGA manager visible to the FPGA framework for PCIe-attached Altera devices.
- Firmware loading clients interact through the generic FPGA manager API while this file handles CvP-specific sequencing.
- The `chkcfg` driver sysfs attribute helps debug low-level configuration failures.

## Risks
- CvP sequencing is order- and timing-sensitive; incorrect bit transitions can leave the PCIe hard IP or FPGA fabric stuck.
- v1 and v2 devices differ in VSEC offset, block size, credit handling, and state clearing, so version detection is critical.
- The BAR mapping fallback to config-space writes changes performance and access paths; both must remain correct.
- Large bitstreams reduce error polling frequency for performance, which can delay failure detection.

## Test/Build Signals
- Build requires `CONFIG_FPGA_MGR_ALTERA_CVP` with PCI support.
- Runtime signals include successful FPGA manager registration, CvP status transitions to `USERMODE`, no `CVP_CONFIG_ERROR_LATCHED`, and optional `chkcfg` validation during large RBF transfers.

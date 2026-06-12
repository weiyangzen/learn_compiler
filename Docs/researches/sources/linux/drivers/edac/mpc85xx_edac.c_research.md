# Research: sources/linux/drivers/edac/mpc85xx_edac.c

## Purpose
- Provides the Freescale/NXP MPC85xx EDAC driver set for three domains: DDR memory controller errors, L2 cache ECC/parity errors, and PCI/PCIe controller errors.
- Bridges platform-device discovery to EDAC core objects for memory-controller, cache-device, and PCI-controller error reporting.
- Adds limited sysfs-based L2 error-injection controls and supports either polling or interrupt-driven reporting via `edac_op_state`.

## Important APIs/Data Structures
- `struct mpc85xx_pci_pdata` and `struct mpc85xx_l2_pdata` from the companion header hold MMIO bases, IRQs, EDAC indices, and mode flags.
- `mpc85xx_pci_check()` / `mpc85xx_pcie_check()`: decode and clear PCI/PCIe error status registers and emit EDAC PCI events.
- `mpc85xx_l2_check()`: reads L2 capture registers, prints syndrome/address data, clears sticky bits, and raises CE/UE events through `edac_device_handle_ce/ue()`.
- `mpc85xx_l2_sysfs_attributes[]`: exposes `inject_data_hi`, `inject_data_lo`, and `inject_ctrl` register accessors for manual testing.
- Platform drivers: `mpc85xx_mc_err_driver`, `mpc85xx_l2_err_driver`, and optional `mpc85xx_pci_err_driver`.

## Control Flow
- Module init normalizes `edac_op_state` to poll or interrupt mode, then registers all supported platform drivers in one batch.
- PCI path:
  - `mpc85xx_pci_err_probe()` allocates `edac_pci_ctl_info`, maps the error-register window, detects PCIe capability, captures original register values, clears pending state, and adds the EDAC PCI device.
  - In polling mode it assigns `pci->edac_check`; in interrupt mode it requests the OF IRQ and the ISR dispatches to PCI or PCIe-specific handlers.
  - Remove restores original error configuration and unregisters the EDAC PCI object.
- L2 path:
  - `mpc85xx_l2_err_probe()` allocates an `edac_device_ctl_info`, maps the L2 error block, clears status, saves `ERRDIS`, installs sysfs attributes, and adds the EDAC device.
  - Interrupt mode enables `L2_ERRINTEN`; polling mode leaves `edac_check` active instead.
  - Runtime error handling reads `ERRDET`, dumps capture registers, clears status, and classifies single-bit ECC as CE versus config/parity/multi-bit conditions as UE.
- DDR memory-controller handling is delegated to `fsl_mc_err_probe()` / `fsl_mc_err_remove()` from `fsl_ddr_edac.c`; this file mainly provides OF match coverage and module-level registration for that path.

## Dependencies
- Includes Linux EDAC core headers plus Freescale/OpenFirmware helpers such as `<linux/fsl/edac.h>`, `<linux/of_address.h>`, and `<linux/of_irq.h>`.
- Uses `fsl_ddr_edac.h` and the externally implemented `fsl_mc_err_probe/remove` functions for the memory-controller portion.
- Relies on big-endian MMIO helpers `in_be32()` / `out_be32()` and OF resource/IRQ parsing.

## Integration Points
- OF match tables bind the driver to many `fsl,*-memory-controller` and `fsl,*-l2-cache-controller` compatibles.
- EDAC integration spans all three EDAC object types: `edac_mc_*` via the Freescale DDR helper, `edac_device_*` for L2 cache, and `edac_pci_*` for PCI.
- Module parameter `edac_op_state` controls whether the runtime integrates with the EDAC poller or direct interrupt delivery.

## Risks
- Global save/restore variables such as `orig_pci_err_cap_dr`, `orig_pci_err_en`, and `orig_l2_err_disable` are shared state; multiple hardware instances could make restore behavior fragile.
- L2 sysfs injection stores use `isdigit(*data)` plus `simple_strtoul()`, which is permissive and older-style parsing.
- Some PCIe invalid-config-address error reporting is deliberately disabled to avoid noisy boot-time logs, which may hide a subset of real faults.
- Error handlers print raw register contents but do not attempt full address decoding, so operational triage still depends on external documentation.

## Test/Build Signals
- Registers three platform drivers and one `edac_op_state` module parameter; build success depends on platform, OF, and optional PCI support.
- Provides explicit L2 injection sysfs knobs, making this the most testable path in the file without external fault hardware.
- Probe functions log success messages such as `PCI err registered` and `L2 err registered`, which are practical bring-up signals.

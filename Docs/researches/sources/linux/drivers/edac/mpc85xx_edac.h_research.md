# Research: sources/linux/drivers/edac/mpc85xx_edac.h

## Purpose
- Defines the MPC85xx EDAC driver's register map, bit masks, logging macro, and private per-device data structures.
- Serves as the hardware contract between `mpc85xx_edac.c` and the underlying L2/PCI error blocks.

## Important APIs/Data Structures
- `MPC85XX_REVISION` and `EDAC_MOD_STR`: module identification strings reused by the implementation.
- `mpc85xx_printk()`: thin wrapper around `edac_printk()` with a fixed subsystem prefix.
- L2 register offsets such as `MPC85XX_L2_ERRDET`, `MPC85XX_L2_ERRINTEN`, and `MPC85XX_L2_ERRADDR`.
- L2 interrupt and error bit masks: `L2_EIE_*`, `L2_EDE_*`, `L2_EDE_CE_MASK`, and `L2_EDE_UE_MASK`.
- PCI/PCIe register offsets and error bits: `PCI_EDE_*`, `PCI_EDE_PERR_MASK`, `MPC85XX_PCI_ERR_*`, and the PCIe-specific disable bits.
- `struct mpc85xx_l2_pdata` and `struct mpc85xx_pci_pdata`: runtime state for MMIO base, IRQ, EDAC index, and PCIe detection.

## Control Flow
- The header contains no executable control flow; its main role is to standardize register addresses and mask usage so the C file can decode hardware status consistently.
- The CE/UE aggregate masks are especially important because the implementation uses them directly to map hardware conditions into EDAC corrected versus uncorrected events.

## Dependencies
- Assumes Linux integer types and the EDAC logging helpers are available through the including C files.
- Closely coupled to the SoC register layout used by the MPC85xx L2 and PCI error blocks.

## Integration Points
- Included by `mpc85xx_edac.c`, which uses nearly every constant here for MMIO probing, status clearing, interrupt enable, and error classification.
- The private pdata structures are the `pvt_info` payload for EDAC PCI and EDAC device control objects allocated in the companion source file.

## Risks
- Bitfield definitions are effectively part of the hardware ABI; any mismatch with SoC revisions would misclassify or fail to clear errors.
- The file does not namespace constants beyond the `MPC85XX_` / `L2_` / `PCI_` prefixes, so accidental reuse elsewhere would be hard to detect.
- `char *name` in the pdata structures assumes the implementation manages storage lifetime correctly.

## Test/Build Signals
- Compile-time success of the companion C file is the main signal because this header provides offsets, masks, and structure layouts only.
- The existence of explicit CE and UE masks suggests intended runtime verification through error injection or real hardware faults.

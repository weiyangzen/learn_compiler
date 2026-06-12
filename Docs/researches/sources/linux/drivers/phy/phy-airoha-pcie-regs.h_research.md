# Research: sources/linux/drivers/phy/phy-airoha-pcie-regs.h

## Purpose
This header defines register offsets and bitfield masks for the Airoha PCIe PHY driver. It covers CSR 2L analog lane registers, PMA registers, Tx/Rx detection timing registers, and Rx AEQ training registers used by `phy-airoha-pcie.c`.

## Important APIs/Data Structures
There are no C structs or functions. The public interface is a large set of `#define` constants grouped by hardware block. CSR 2L definitions include common lane enable/trim, JCPLL, TXPLL, clock output, TX lane, RX lane, and CDR fields. PMA definitions include power, calibration, signal detect, software reset, forced analog control, FLL IDAC storage, and PCIe generation-specific tuning fields. DTIME and RX AEQ sections define timing fields used during PHY initialization.

## Control Flow
There is no runtime control flow. The driver includes the header and uses the offsets with `readl()`/`writel()` helpers plus `FIELD_PREP` and `FIELD_GET` to program individual fields.

## Dependencies
The header expects Linux bit helpers such as `BIT()` and `GENMASK()` to be available from the including C file. It is tightly coupled to the Airoha PCIe PHY implementation because the register names are used directly by that source file.

## Integration Points
The direct integration point is `sources/linux/drivers/phy/phy-airoha-pcie.c`. The hardware integration points are the platform resources named by the driver: `csr-2l`, `pma0`, `pma1`, `p0-xr-dtime`, `p1-xr-dtime`, and `rx-aeq`.

## Risks
A wrong offset or mask can corrupt analog PHY programming and may surface only as PCIe link instability. Naming inconsistencies such as lowercase fragments in a few macro names increase typo risk. Because the file contains hardware-tuning definitions rather than logic, validation depends on the consumer driver using each mask with the correct register block and lane.

## Test/Build Signals
Build signals include successful compilation of `phy-airoha-pcie.c` with these macros. Runtime signals include successful PHY init/exit and PCIe link training across the generations targeted by the tuning fields.

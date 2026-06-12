# Research: sources/linux/drivers/soc/fsl/Kconfig

## Purpose
Defines the top-level NXP/Freescale QorIQ SoC driver options and includes subordinate QMan/BMan and QE configuration.

## Important APIs/Data Structures
Options include `FSL_GUTS`, `FSL_MC_DPIO`, `DPAA2_CONSOLE`, and `FSL_RCPM`. It sources `drivers/soc/fsl/qbman/Kconfig` and `drivers/soc/fsl/qe/Kconfig`.

## Control Flow
Kconfig selection determines which SoC support objects and subdirectories are built by the companion Makefile.

## Dependencies
`FSL_MC_DPIO` depends on the FSL MC bus and networking, selects SOC_BUS, FSL_GUTS, and DIMLIB. `DPAA2_CONSOLE` depends on OF and Layerscape or compile testing. `FSL_RCPM` depends on PM sleep and ARM/ARM64.

## Integration Points
The options gate DPAA1 QBMan, DPAA2 DPIO service, GUTS SoC identity, DPAA2 console, and RCPM power-management support.

## Risks
Dependency mistakes can produce missing symbols across tightly coupled FSL subsystems, especially DPIO selecting GUTS and DIM support.

## Test/Build Signals
Menuconfig should show these options under QorIQ SoC drivers. Selected options should correspond to object/subdirectory inclusion in `drivers/soc/fsl/Makefile`.

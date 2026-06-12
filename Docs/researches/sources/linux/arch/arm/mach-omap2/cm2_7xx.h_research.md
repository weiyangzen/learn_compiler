# Research: sources/linux/arch/arm/mach-omap2/cm2_7xx.h

## Purpose
This auto-generated header defines DRA7xx `CM_CORE` register layout: base address, instance offsets, and clockdomain offsets for the main CM block.

## Important APIs/Data Structures
Important macros include `DRA7XX_CM_CORE_BASE`, `DRA7XX_CM_CORE_REGADDR(inst, reg)`, instance offsets for `CORE`, `IVA`, `CAM`, `DSS`, `GPU`, `L3INIT`, `CUSTEFUSE`, and `L4PER`, and clockdomain offsets like `DRA7XX_CM_CORE_L3INIT_PCIE_CDOFFS` and `DRA7XX_CM_CORE_L4PER_L4PER3_CDOFFS`.

## Control Flow
There is no local control flow. The header provides register-offset constants to other code.

## Dependencies
It depends on the standard OMAP address translation environment and is consumed heavily by `clockdomains7xx_data.c` and DRA7xx PRCM support code.

## Integration Points
Clockdomain data files use these offsets directly to define DRA7xx core and peripheral clockdomains. Any generic OMAP4-style CM backend that targets DRA7xx also relies on the same offset model.

## Risks
This file mixes top-level block offsets with several sub-clockdomain offsets in `L3INIT` and `L4PER`; confusion there can produce broken dependency management for PCIe, GMAC, or the extra `L4PER2/3` domains. The non-zero `CKGEN_INST` offset also stands out as something consumers must not assume matches earlier SoCs.

## Test/Build Signals
There are no local tests. The build signal is successful compilation of DRA7xx clockdomain code. Runtime signals are correct DRA7xx CM access and stable peripheral-domain transitions.

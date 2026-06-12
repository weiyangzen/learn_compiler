# Research: sources/linux/arch/powerpc/sysdev/xive/Kconfig

## Purpose
Defines the PowerPC XIVE configuration symbols and their relationship to native PowerNV and pSeries-style backends.

## Important APIs/Data Structures
The build-time symbols are `CONFIG_PPC_XIVE`, `CONFIG_PPC_XIVE_NATIVE`, and `CONFIG_PPC_XIVE_SPAPR`. `PPC_XIVE` selects `PPC_SMP_MUXED_IPI` and `HARDIRQS_SW_RESEND`, while the backend symbols select `PPC_XIVE`.

## Control Flow
This file only drives configuration resolution. Enabling either backend symbol automatically enables the common XIVE core symbol, with `PPC_XIVE_NATIVE` additionally depending on `PPC_POWERNV`.

## Dependencies
Depends on Kconfig processing and on the companion `xive/Makefile` for object selection.

## Integration Points
The file determines whether the XIVE common and backend sources in the sibling directory are compiled into the kernel.

## Risks
As with the XICS Kconfig, the risk is mostly configuration drift: if a platform needs XIVE support but the backend symbol is not selected, the build can succeed without the expected runtime support.

## Test/Build Signals
The primary signal is correct symbol expansion into the built object list. There are no runtime tests here.

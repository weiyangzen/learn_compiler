# Research: sources/linux/arch/powerpc/sysdev/xics/Kconfig

## Purpose
Defines the core XICS interrupt-controller configuration symbols and the subordinate switches for selecting native, hypervisor, and RTAS-backed presentation/source-controller implementations.

## Important APIs/Data Structures
The key build-time interfaces are `CONFIG_PPC_XICS`, `CONFIG_PPC_ICP_NATIVE`, `CONFIG_PPC_ICP_HV`, `CONFIG_PPC_ICS_RTAS`, and `CONFIG_PPC_ICS_NATIVE`. There are no runtime data structures in the file.

## Control Flow
Kconfig control is declarative: enabling `PPC_XICS` also selects `PPC_SMP_MUXED_IPI` and `HARDIRQS_SW_RESEND`, while the other symbols independently gate compilation of specific backend objects.

## Dependencies
Depends on Kconfig symbol resolution in the PowerPC architecture tree and on the matching object selections in `xics/Makefile`.

## Integration Points
This file controls which XICS code paths are built and therefore which init fallbacks in `xics-common.c` can succeed on a given kernel configuration.

## Risks
Configuration mismatches can remove needed ICP/ICS backends without obvious compile errors elsewhere. Because several symbols are `def_bool n`, board/platform Kconfig logic elsewhere must opt them in correctly.

## Test/Build Signals
Build-time symbol resolution is the main signal. Successful linkage of the intended backend objects confirms the Kconfig/Makefile pair is aligned.

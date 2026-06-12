# Research: sources/linux/arch/powerpc/platforms/52xx/Kconfig

## Purpose
This Kconfig file defines the build-time feature surface for PowerPC MPC52xx platform support, including generic/simple boards, specific board ports, and an erratum workaround option.

## Important APIs/Data Structures
The important interface is the set of config symbols: `PPC_MPC52xx`, `PPC_MPC5200_SIMPLE`, `PPC_EFIKA`, `PPC_LITE5200`, `PPC_MEDIA5200`, and `PPC_MPC5200_BUGFIX`. The selected subsystems include `COMMON_CLK`, `HAVE_PCI`, `PPC_RTAS`, and `PPC_HASH_MMU_NATIVE`.

## Control Flow
There is no runtime control flow. Selection of symbols determines which board files and common infrastructure objects are compiled and whether PCI and erratum-specific code paths are enabled.

## Dependencies
Depends on `PPC_BOOK3S_32` at the top level, with per-board dependencies on `PPC_MPC52xx`. Some options select additional architecture or firmware support.

## Integration Points
The file drives the sibling `Makefile` and gates code paths inside platform sources, especially the PCI bugfix path and board-specific PM support.

## Risks
Config combinations materially change runtime behavior. In particular, the generic board option assumes firmware correctness, and the bugfix option changes PCI configuration access behavior for early MPC5200 silicon.

## Test/Build Signals
Build signals are whether board objects and PM/PIC/PCI code compile into the kernel. Runtime signals are indirect through the presence or absence of the corresponding machine descriptors and workaround code paths.

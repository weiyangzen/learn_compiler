# Research: sources/linux/arch/powerpc/platforms/embedded6xx/Kconfig

## Purpose
Defines the board-selection matrix for a family of embedded 6xx/7xx/7xxx PowerPC platforms, including NAS devices, Tsi108 boards, GameCube/Wii, and supporting common subfeatures. It is the control plane for which embedded board files become active.

## Important APIs/Data Structures
The file defines `EMBEDDED6xx` and board symbols such as `LINKSTATION`, `STORCENTER`, `PPC_HOLLY`, `MVME5100`, `GAMECUBE`, `WII`, and helper/internal symbols like `TSI108_BRIDGE`, `MPC10X_BRIDGE`, `GAMECUBE_COMMON`, and `USBGECKO_UDBG`. Each symbol selects relevant interrupt, PCI, serial debug, or image-format support.

## Control Flow
Kconfig first enables the umbrella `EMBEDDED6xx` platform, then exposes board choices whose dependencies derive from that symbol. Selecting a board cascades into the right support infrastructure, for example MPIC and MPC10X bridge logic for NAS boards or common GameCube support for both GameCube and Wii.

## Dependencies
Depends on `PPC_BOOK3S_32` and is explicitly `BROKEN_ON_SMP`, reflecting a uniprocessor-focused platform family. It in turn drives dependencies on MPIC, FSL_SOC, indirect PCI, TSI108, and optional USB Gecko debug support.

## Integration Points
Feeds the `embedded6xx/Makefile`, which maps the chosen symbols to translation units. The selected helper symbols also explain cross-file assumptions in board code, such as availability of `flipper-pic`, `hlwd-pic`, or MPC10X bridge constants.

## Risks
Configuration skew is the main risk: board files assume their selected infrastructure is present and often encode fixed addresses and firmware compatibility strings. Because multiple unrelated boards live behind one umbrella menu, careless symbol changes can break only one niche board and go unnoticed.

## Test/Build Signals
Useful signals are successful menu exposure, correct object selection for each board, and no link failures from missing bridge or interrupt support. Board-specific builds for Linkstation, Holly, GameCube/Wii, and MVME5100 are the meaningful validation matrix.

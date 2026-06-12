# Research: sources/linux/arch/powerpc/boot/cuboot-52xx.c

## Purpose
This board wrapper adapts older U-Boot firmware data for MPC5200-class systems into the generic boot-wrapper environment and patches the device tree with clock, memory, MAC, and SOC frequency data.

## Important APIs / Data Structures
The static `bd_t bd` buffer stores copied U-Boot board info via `CUBOOT_INIT()`. `platform_fixups()` is the key runtime hook, and `platform_init()` is the entrypoint invoked from `crt0.S`.

## Control Flow
`platform_init()` copies board data, initializes the embedded FDT, starts the serial console, and registers `platform_fixups()`. Later, the fixup function patches memory, MAC addresses, CPU clocks, finds the SOC node by devtype or compatibility, sets `bus-frequency`, reads a divider from MMIO, derives `system-frequency`, and writes that into the tree.

## Dependencies
It depends on `cuboot.h`, `ppcboot.h`, boot-wrapper device-tree helpers, and direct MMIO access via `io.h`.

## Integration Points
The file plugs into the common cuboot flow shared by several old-U-Boot boards. It also relies on the wrapper Makefile selecting it under `CONFIG_PPC_MPC52xx`.

## Risks
SOC node lookup is intentionally heuristic because DTS naming is inconsistent. If firmware board-info fields or SOC register layouts differ, the resulting clock properties may be wrong.

## Test / Build Signals
Build signal is inclusion in `cuImage.lite5200*` and related targets. Runtime signals include correct memory sizing, console bring-up, and accurate SOC/system-frequency properties in the resulting FDT.

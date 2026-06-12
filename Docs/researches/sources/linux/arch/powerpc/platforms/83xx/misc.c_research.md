# Research: sources/linux/arch/powerpc/platforms/83xx/misc.c

## Purpose
This file provides the shared 83xx platform foundation: restart register mapping and reset, timebase enable, IPIC initialization, OF platform-device publication, PCI bridge discovery, generic IMMR BAT setup, and a machine-check handler for watchdog-triggered NMIs.

## Important APIs/Data Structures
The central state is `restart_reg_base`. Public APIs include `mpc83xx_restart()`, `mpc83xx_time_init()`, `mpc83xx_ipic_init_IRQ()`, `mpc83xx_declare_of_platform_devices()`, `mpc83xx_setup_pci()`, `mpc83xx_setup_arch()`, and `machine_check_83xx()`.

## Control Flow
An `arch_initcall` maps the restart block early. At runtime, board setup can call `mpc83xx_setup_arch()` to map the IMMR window via BATs. IRQ setup locates the IPIC node, initializes the controller, and resets priorities. PCI setup scans for compatible PCI or PCIe nodes and adds bridges. `machine_check_83xx()` special-cases watchdog MCP machine checks and otherwise falls back to generic handling.

## Dependencies
Depends on fixed IMMR offsets, IPIC, OF platform probing, FSL PCI helpers, BAT mapping helpers, and low-level debugger support.

## Integration Points
Nearly every 83xx board file in the subset delegates most machine operations to this shared file.

## Risks
The code relies on fixed IMMR offsets and assumes `get_immrbase()` is correct. The machine-check handler only treats one MCP/watchdog case specially; other machine checks still rely on generic handling.

## Test/Build Signals
Build signals are shared symbol linkage and the `arch_initcall` for restart mapping. Runtime signals include restart success, timebase activation, IPIC initialization, and device publication on matching buses.

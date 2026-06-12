# Research: sources/linux/arch/powerpc/platforms/embedded6xx/linkstation.c

## Purpose
Implements board bring-up for Buffalo Linkstation and Kurobox systems built around MPC8241-class hardware. It covers machine registration, OF device population, PCI bridge setup, MPIC configuration, and AVR-based restart/power-off flows.

## Important APIs/Data Structures
Defines `linkstation_add_bridge()`, `linkstation_setup_arch()`, `linkstation_setup_pci()`, `linkstation_init_IRQ()`, `linkstation_restart()`, `linkstation_power_off()`, `linkstation_probe()`, and `define_machine(linkstation)`. It also declares an OF bus match table for child-device population.

## Control Flow
An early machine device initcall probes OF buses, while the machine descriptor later announces the board, discovers MPC10X PCI bridges, configures an MPIC with separate ISUs for PCI, I2C, and DUART interrupts, and installs AVR-driven restart/power-off hooks. Restart and halt paths continuously send AVR commands after disabling interrupts until firmware resets or powers the unit down.

## Dependencies
Depends on MPC10X bridge constants from `mpc10x.h`, generic OF platform probing, MPIC support, indirect PCI setup, and AVR UART helpers implemented in `ls_uart.c`. It also uses `pm_power_off` integration from the generic kernel power path.

## Integration Points
This file is the board-level coordinator for the Linkstation platform, relying on `ls_uart.c` for hardware control and `mpc10x` bridge support for PCI discovery. The machine descriptor exposes the platform to generic PowerPC boot and IRQ code.

## Risks
The board-control loops never return and assume the AVR command path is functioning, so failures can leave the machine spinning forever with interrupts disabled. PCI setup also assumes firmware provides valid `bus-range` and compatible-node information for the bridge.

## Test/Build Signals
Build signal is successful inclusion when `CONFIG_LINKSTATION` is enabled. Runtime signal is correct OF child population, working PCI/MPIC bring-up, and restart or power-off behavior that reaches the AVR instead of hanging silently.

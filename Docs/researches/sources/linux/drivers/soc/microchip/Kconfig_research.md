# Research: sources/linux/drivers/soc/microchip/Kconfig

## Purpose
This Kconfig file declares Microchip PolarFire SoC support options for the GPIO interrupt mux, mailbox-backed system controller, and syscon/MFD wrappers needed by core SoC blocks.

## Important APIs/Data Structures
The important symbols are `POLARFIRE_SOC_IRQ_MUX`, `POLARFIRE_SOC_SYS_CTRL`, and `POLARFIRE_SOC_SYSCONS`. Their dependency and select clauses pull in `ARCH_MICROCHIP`, `POLARFIRE_SOC_MAILBOX`, `MTD`, `REGMAP`, `REGMAP_MMIO`, and `MFD_CORE` as needed.

## Control Flow
Kconfig evaluation exposes the IRQ mux and syscon drivers as default-enabled bools on Microchip architecture builds, while the system controller is a tristate gated by mailbox and MTD support. The selected symbols are consumed by the sibling Makefile to include the relevant objects.

## Dependencies
The IRQ mux depends on Microchip architecture support and selects MMIO regmap infrastructure. The system controller depends on the PolarFire mailbox and MTD because it uses mailbox transactions and may expose flash. The syscon option depends on Microchip architecture support and selects MFD core for child device registration.

## Integration Points
The symbols connect device-tree-described PolarFire system blocks to `mpfs-irqmux.o`, `mpfs-sys-controller.o`, `mpfs-control-scb.o`, and `mpfs-mss-top-sysreg.o`. They also influence availability of reset, clock, TVS, RNG, generic service, and auto-update platform children spawned by those drivers.

## Risks
Disabling `POLARFIRE_SOC_SYSCONS` on PolarFire can break clocks and resets, as stated in the help text. Building the system controller without mailbox or MTD is prevented, but board configs that omit the symbol lose exported MPFS controller APIs. The help text says the module name is `mpfs_system_controller`, while the Makefile builds `mpfs-sys-controller.o`, so documentation and actual module naming should be checked when packaging.

## Test/Build Signals
Configuration tests should verify that `ARCH_MICROCHIP=y` defaults the bool drivers on, that `POLARFIRE_SOC_SYS_CTRL=m` builds as a module when dependencies are modules or enabled, and that `make olddefconfig` selects the regmap/MFD prerequisites.

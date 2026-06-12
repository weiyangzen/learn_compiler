# Research: sources/linux/arch/powerpc/platforms/85xx/bsc913x_qds.c

## Purpose
This file implements board support for the Freescale BSC9132 QDS. It initializes the MPIC interrupt controller, optionally brings up SMP support, assigns the primary PCI controller, publishes devices, and defines the machine descriptor.

## Important APIs/Data Structures
Important helpers are `bsc913x_qds_pic_init()` and `bsc913x_qds_setup_arch()`. The board is registered through `define_machine(bsc9132_qds)`, and device publication is hooked through `machine_arch_initcall(..., mpc85xx_common_publish_devices)`.

## Control Flow
IRQ setup allocates an MPIC with big-endian/single-destination flags and initializes it. Architecture setup optionally runs `mpc85xx_smp_init()` under `CONFIG_SMP`, calls `fsl_pci_assign_primary()`, and emits a board banner. The machine descriptor then routes interrupts via `mpic_get_irq` and, when PCI is enabled, installs `fsl_pcibios_fixup_bus`.

## Dependencies
Depends on MPIC support, shared 85xx SoC helpers, optional SMP initialization, FSL PCI helpers, and the generic 85xx machine infrastructure from headers.

## Integration Points
Integrates with the shared 85xx device-publication path and with PCI setup through `fsl_pci_assign_primary()` and optional bus fixups.

## Risks
The file assumes MPIC allocation succeeds and that the generic 85xx publish/devices path is sufficient for the board. PCI setup is only lightly customized, so firmware and DT correctness remain important.

## Test/Build Signals
Build signals are the machine descriptor, optional SMP linkage, and shared publish-devices linkage. Runtime indicators are the board banner, successful MPIC initialization, and correct interrupt routing.

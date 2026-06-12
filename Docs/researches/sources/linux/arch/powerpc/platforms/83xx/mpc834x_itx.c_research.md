# Research: sources/linux/arch/powerpc/platforms/83xx/mpc834x_itx.c

## Purpose
This file implements support for the MPC834x ITX board by combining generic 83xx setup, board-specific LocalBus OF probing, and 834x USB configuration.

## Important APIs/Data Structures
It defines the `mpc834x_itx_ids` match table for `fsl,pq2pro-localbus`, a small wrapper `mpc834x_itx_declare_of_platform_devices()`, and the `define_machine(mpc834x_itx)` descriptor.

## Control Flow
The machine initcall first publishes the generic 83xx platform devices and then probes LocalBus children matching the ITX-specific table. Architecture setup calls `mpc83xx_setup_arch()` followed by `mpc834x_usb_cfg()`. Other machine hooks are shared.

## Dependencies
Depends on OF platform probing, common 83xx helpers, FSL PCI support, IPIC, and the 834x USB helper.

## Integration Points
Adds LocalBus child registration on top of the generic 83xx bus publication path for DTs compatible with `MPC834xMITX`.

## Risks
The file assumes the bootloader already handled PCI initialization, as stated in Kconfig help, so generic discovery may not be enough on broken firmware.

## Test/Build Signals
Build signals are the machine descriptor and LocalBus probe wrapper. Runtime indicators are successful device publication and USB setup.

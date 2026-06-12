# Research: sources/linux/arch/powerpc/platforms/83xx/mpc836x_rdk.c

## Purpose
This is the board file for the MPC836x RDK/ZOOM board. It is intentionally minimal and relies almost entirely on generic 83xx infrastructure.

## Important APIs/Data Structures
The file contains `mpc836x_rdk_setup_arch()` and the `define_machine(mpc836x_rdk)` descriptor, plus a machine initcall for generic device publication.

## Control Flow
Architecture setup just calls `mpc83xx_setup_arch()`. All remaining operations, including PCI discovery, IRQ initialization, timebase setup, restart, and progress reporting, are delegated through the machine descriptor.

## Dependencies
Depends on the common 83xx helper layer and IPIC/FSL PCI support.

## Integration Points
Selected for DTs compatible with `fsl,mpc8360rdk`.

## Risks
Because there are no board-specific quirks here, correctness depends on device tree and firmware already being aligned with generic 83xx expectations.

## Test/Build Signals
Build signals are machine registration and shared-symbol linkage. Runtime selection depends on compatible matching.

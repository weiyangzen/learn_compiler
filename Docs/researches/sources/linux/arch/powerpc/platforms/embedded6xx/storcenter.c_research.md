# Research: sources/linux/arch/powerpc/platforms/embedded6xx/storcenter.c

## Purpose
Implements board support for the IOMEGA StorCenter platform. It handles OF child probing, MPC10X PCI bridge discovery, MPIC setup, and a firmware-return restart path.

## Important APIs/Data Structures
Defines `storcenter_device_probe()`, `storcenter_add_bridge()`, `storcenter_setup_arch()`, `storcenter_setup_pci()`, `storcenter_init_IRQ()`, `storcenter_restart()`, and `define_machine(storcenter)`. It uses a small OF match table for platform-bus probing.

## Control Flow
An early machine device initcall populates `soc` devices from OF. The machine descriptor later announces the platform, scans for MPC10X PCI nodes and configures indirect PCI access, allocates an MPIC with separate serial and internal ISUs, and on restart forces the exception prefix high before spinning so firmware can take control.

## Dependencies
Depends on `mpc10x.h` bridge constants, OF platform probing, indirect PCI setup, and MPIC core helpers. Unlike Linkstation, it does not depend on an AVR side channel for reset or power control.

## Integration Points
Integrates the StorCenter board with the generic PowerPC machine registration path and PCI core. The file shares bridge assumptions with other MPC10X-based embedded6xx boards but maintains its own IRQ sizing and restart semantics.

## Risks
Restart is effectively a handoff to firmware rather than an explicit hardware reset, so behavior depends on platform firmware honoring the high exception prefix path. The board file also lacks a custom power-off hook, limiting shutdown behavior to generic platform support.

## Test/Build Signals
Build signal is successful inclusion under `CONFIG_STORCENTER`. Runtime signal is correct PCI discovery, working MPIC interrupt routing, child-device population from OF, and a restart path that returns control to firmware instead of hanging unexpectedly.

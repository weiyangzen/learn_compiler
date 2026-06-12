# Research: sources/linux/arch/powerpc/platforms/83xx/asp834x.c

## Purpose
This is a small board file for the Analogue & Micro ASP8347E board. It mostly reuses generic 83xx setup and adds the 834x USB configuration step.

## Important APIs/Data Structures
The core API is `asp834x_setup_arch()` plus the `define_machine(asp834x)` descriptor. Device publication is registered with `machine_device_initcall(asp834x, mpc83xx_declare_of_platform_devices)`.

## Control Flow
Setup delegates to `mpc83xx_setup_arch()` and then runs `mpc834x_usb_cfg()`. The machine descriptor reuses generic PCI discovery, IPIC IRQ setup, restart, and timebase initialization.

## Dependencies
Depends on common 83xx helpers from `misc.c`, the 834x USB setup helper, and IPIC.

## Integration Points
Serves boards compatible with `analogue-and-micro,asp8347e`, reusing the shared 83xx platform infrastructure almost entirely.

## Risks
Board differentiation is minimal, so any platform quirks not covered by generic 83xx setup or USB configuration would be unhandled here.

## Test/Build Signals
Build signals are the machine descriptor and USB-helper linkage. Runtime selection is based on the compatible string and successful USB pin/clock setup.

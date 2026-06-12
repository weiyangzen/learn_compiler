# Research: sources/linux/arch/powerpc/platforms/83xx/Kconfig

## Purpose
This Kconfig file defines the 83xx board portfolio, shared SoC feature toggles, and the implicit CPU-family helper symbols used by USB and math-emulation support.

## Important APIs/Data Structures
Key config symbols include `PPC_83xx`, board entries such as `MPC830x_RDB`, `MPC831x_RDB`, `MPC832x_RDB`, `MPC834x_ITX`, `MPC836x_RDK`, `MPC837x_RDB`, `ASP834x`, and `KMETER1`, plus helper booleans `PPC_MPC831x`, `PPC_MPC832x`, `PPC_MPC834x`, and `PPC_MPC837x`.

## Control Flow
There is no runtime flow. Config selection controls which board files, USB-setup helpers, and suspend support objects are compiled and which subarchitectures select IPIC, FSL PCI, QE, GTM, and other subsystems.

## Dependencies
Depends on `PPC_BOOK3S_32` and selects `PPC_UDBG_16550`, `HAVE_PCI`, `FSL_SOC`, `IPIC`, and `FSL_PCI` where appropriate.

## Integration Points
Drives the 83xx `Makefile`, gates per-board machine descriptors, and enables helper files such as `usb_831x.c`, `usb_834x.c`, and `usb_837x.c`.

## Risks
The helper CPU-family symbols are intentionally broad and can enable shared USB code beyond a single board. Misconfigurations can compile in board support that assumes unavailable peripherals or firmware setup.

## Test/Build Signals
The resulting object set and machine descriptors in the final kernel image are the primary build signals. Runtime behavior is indirect through those compiled choices.

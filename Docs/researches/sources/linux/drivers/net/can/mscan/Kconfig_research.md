# Research: sources/linux/drivers/net/can/mscan/Kconfig

## Purpose
This Kconfig file declares support for Freescale/Motorola MSCAN controllers and the MPC5xxx platform binding. It gates the MSCAN family to PowerPC platforms and exposes the MPC5200/MPC5121 onboard CAN driver.

## Important APIs/data structures
The main symbols are `CAN_MSCAN` and `CAN_MPC5XXX`. `CAN_MSCAN` is a tristate depending on `PPC`. `CAN_MPC5XXX` depends on `PPC_MPC52xx || PPC_MPC512x` and describes the module name `mscan-mpc5xxx.ko`.

## Control flow
Kconfig first offers generic MSCAN support on PowerPC. When enabled, the nested MPC5xxx option becomes available for supported SoC families. Enabling `CAN_MPC5XXX` causes the Makefile to link both the generic MSCAN core and MPC5xxx platform glue into one module.

## Dependencies
The dependencies reflect the source code's use of PowerPC-specific headers, device-tree helpers, MPC5xxx clock logic, and the `MSCAN_FOR_MPC5XXX` register layout condition in `mscan.h`.

## Integration points
The symbols are consumed by `sources/linux/drivers/net/can/mscan/Makefile`. They also determine whether `CONFIG_PPC_MPC52xx` and `CONFIG_PPC_MPC512x` conditional code in `mpc5xxx_can.c` can provide real clock helpers.

## Risks
Because `CAN_MSCAN` depends on PPC, compile-test coverage on non-PPC is intentionally limited. Selecting MPC5xxx without the relevant SoC support would leave clock helper stubs returning zero and probe failing.

## Test/build signals
Build validation should cover `CAN_MPC5XXX=m` on MPC52xx and MPC512x configurations. Expected output is the composite `mscan-mpc5xxx` module containing `mscan.o` and `mpc5xxx_can.o`.

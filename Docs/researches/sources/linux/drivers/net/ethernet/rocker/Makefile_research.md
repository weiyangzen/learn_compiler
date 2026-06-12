# Research: sources/linux/drivers/net/ethernet/rocker/Makefile

## Purpose
This Makefile describes how the Rocker switch driver is built when `CONFIG_ROCKER` is enabled. It turns the driver configuration symbol into one composite object.

## Important APIs/Data Structures
`obj-$(CONFIG_ROCKER) += rocker.o` adds the composite Rocker object to the kernel build as built-in or module depending on the Kconfig tristate. `rocker-y := rocker_main.o rocker_tlv.o rocker_ofdpa.o` lists the implementation objects linked into `rocker.o`.

## Control Flow
There is no runtime control flow. Kbuild evaluates `CONFIG_ROCKER`; if it is `y` or `m`, it compiles the three component objects and links them into the Rocker driver object.

## Dependencies
The Makefile depends on the Kconfig symbol from `Kconfig` and on the three implementation files named here. The component list implies dependencies between main PCI/netdev logic, TLV encoding/decoding helpers, and OF-DPA world support.

## Integration Points
This file is consumed by the parent Ethernet driver build system. Its output corresponds to the module name documented in Kconfig: `rocker`.

## Risks
Forgetting to list a new Rocker source file in `rocker-y` would cause missing symbols at link time or disabled functionality. Renaming any component file requires updating this Makefile in lockstep.

## Test/Build Signals
Build signals are successful compilation of `rocker_main.o`, `rocker_tlv.o`, and `rocker_ofdpa.o`, followed by a linked `rocker.o` for built-in or modular configurations. A modular build should produce a `rocker` module.

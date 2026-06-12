# Research: sources/linux/drivers/virt/Kconfig

## Purpose
This Kconfig file defines the top-level virtualization drivers menu and includes submenus for specific virtualization support drivers.

## Important APIs/Data Structures
Primary symbols are `VIRT_DRIVERS`, `VMGENID`, and `FSL_HV_MANAGER`. The file sources additional Kconfig files for vboxguest, Nitro Enclaves, ACRN, and confidential-computing drivers.

## Control Flow
`menuconfig VIRT_DRIVERS` gates most virtualization driver options. Inside the `if VIRT_DRIVERS` block, VM generation ID, Freescale hypervisor manager, vboxguest, Nitro Enclaves, and ACRN options are visible. The confidential-computing submenu is sourced after the block, so it is not gated by `VIRT_DRIVERS` in this file.

## Dependencies
`FSL_HV_MANAGER` depends on `FSL_SOC` and selects `EPAPR_PARAVIRT`. `VMGENID` has no dependency in this snippet and defaults to `y`.

## Integration Points
The selected symbols map to objects and subdirectories in `drivers/virt/Makefile`. The ACRN source statement connects this top-level menu to the ACRN HSM configuration in the listed subset.

## Risks
The broad `VIRT_DRIVERS` gate can hide ACRN and other driver options entirely. `VMGENID` defaulting to built-in may affect minimal configurations unless disabled.

## Test/Build Signals
Build validation is Kconfig parsing with `VIRT_DRIVERS` on/off and checking that Makefile object selection follows the resulting symbols.

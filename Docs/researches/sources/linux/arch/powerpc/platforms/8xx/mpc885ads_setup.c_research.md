# Research: sources/linux/arch/powerpc/platforms/8xx/mpc885ads_setup.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/mpc885ads_setup.c` is board support code for `mpc885_ads`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `init_ioports`, `declare_of_platform_devices`, `define_machine`.

## Important APIs/Data Structures
Key entry points are `init_ioports`, `mpc885ads_setup_arch`, `declare_of_platform_devices`, `define_machine`. Important local data structures include `cpm_pin`, `device_node`, `of_device_id`. The machine-descriptor surface is exposed through `mpc885_ads`. Direct header coupling is visible through includes such as `linux/init.h`, `linux/module.h`, `linux/param.h`, `linux/string.h`, `linux/ioport.h`, `linux/device.h`, `linux/delay.h`, `linux/fsl_devices.h`, ....

## Control Flow
Build-time registration occurs through `machine_device_initcall(mpc885_ads, declare_of_platform_devices)`. At boot, the matching machine descriptor `mpc885_ads` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `init_ioports`, `declare_of_platform_devices`, `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/init.h`, `linux/module.h`, `linux/param.h`, `linux/string.h`, `linux/ioport.h`, `linux/device.h`, `linux/delay.h`, `linux/fsl_devices.h`, `linux/mii.h`, `linux/of_address.h`, .... Visible config gates include `CONFIG_MPC8xx_SECOND_ETH_FEC2`, `CONFIG_MPC8xx_SECOND_ETH_SCC3`. Device-tree bindings or compatible strings referenced directly include `fsl,mpc885ads-bcsr`, `soc`, `cpm`, `localbus`, `fsl,mpc885ads`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `mpc885_ads` and through init registrations `machine_device_initcall(mpc885_ads, declare_of_platform_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_MPC8xx_SECOND_ETH_FEC2`, `CONFIG_MPC8xx_SECOND_ETH_SCC3`. Runtime presence is signaled by registrations such as `machine_device_initcall(mpc885_ads, declare_of_platform_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.

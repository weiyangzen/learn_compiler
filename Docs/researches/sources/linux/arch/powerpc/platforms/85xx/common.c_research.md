# Research: sources/linux/arch/powerpc/platforms/85xx/common.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/common.c` provides shared platform glue used by multiple boards in the same SoC family. Its job is to publish common OF-described devices and, where present, to initialize family-wide facilities such as cascaded CPM/QE interrupt or pinmux support, reducing duplication across individual machine descriptors.

## Important APIs/Data Structures
Key entry points are `mpc85xx_common_publish_devices`, `cpm2_cascade`, `mpc85xx_cpm2_pic_init`, `mpc85xx_qe_par_io_init`. Important local data structures include `fsl_pm_ops`, `of_device_id`, `irq_desc`, `irq_chip`, `device_node`. Direct header coupling is visible through includes such as `linux/of.h`, `linux/of_irq.h`, `linux/of_platform.h`, `asm/fsl_pm.h`, `soc/fsl/qe/qe.h`, `sysdev/cpm2_pic.h`, `mpc85xx.h`.

## Control Flow
The core path is driven by the exported helpers `mpc85xx_common_publish_devices`, `cpm2_cascade`, `mpc85xx_cpm2_pic_init`, `mpc85xx_qe_par_io_init`. Boards call the publish helper via machine initcalls such as , and optional CPM2/QE helper paths walk the device tree to map cascade interrupts or configure QE `par_io` state before drivers probe.

## Dependencies
Compile-time dependencies include `linux/of.h`, `linux/of_irq.h`, `linux/of_platform.h`, `asm/fsl_pm.h`, `soc/fsl/qe/qe.h`, `sysdev/cpm2_pic.h`, `mpc85xx.h`. Visible config gates include `CONFIG_CPM2`, `CONFIG_QUICC_ENGINE`. Device-tree bindings or compatible strings referenced directly include `soc`, `simple-bus`, `cpm`, `localbus`, `fsl,qe`, `fsl,cpm2`, `fsl,srio`, `fsl,eloplus-dma`, ....

## Integration Points
Its primary integration point is `of_platform_bus_probe()`, which turns selected device-tree nodes into devices for later driver probing.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_CPM2`, `CONFIG_QUICC_ENGINE`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.

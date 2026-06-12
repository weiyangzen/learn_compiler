# Research: sources/linux/arch/powerpc/platforms/8xx/adder875.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/adder875.c` is board support code for `adder875`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `init_ioports`, `adder875_setup`, `declare_of_platform_devices`, `define_machine`.

## Important APIs/Data Structures
Key entry points are `init_ioports`, `adder875_setup`, `declare_of_platform_devices`, `define_machine`. Important local data structures include `cpm_pin`, `of_device_id`. The machine-descriptor surface is exposed through `adder875`. Direct header coupling is visible through includes such as `linux/init.h`, `linux/of_platform.h`, `asm/time.h`, `asm/machdep.h`, `asm/cpm1.h`, `asm/8xx_immap.h`, `asm/udbg.h`, `mpc8xx.h`, ....

## Control Flow
Build-time registration occurs through `machine_device_initcall(adder875, declare_of_platform_devices)`. At boot, the matching machine descriptor `adder875` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `init_ioports`, `adder875_setup`, `declare_of_platform_devices`, `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/init.h`, `linux/of_platform.h`, `asm/time.h`, `asm/machdep.h`, `asm/cpm1.h`, `asm/8xx_immap.h`, `asm/udbg.h`, `mpc8xx.h`, `pic.h`. Device-tree bindings or compatible strings referenced directly include `simple-bus`, `analogue-and-micro,adder875`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `adder875` and through init registrations `machine_device_initcall(adder875, declare_of_platform_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Runtime presence is signaled by registrations such as `machine_device_initcall(adder875, declare_of_platform_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.

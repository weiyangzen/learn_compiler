# Research: sources/linux/drivers/clk/spear/spear1340_clock.c

## Purpose
This file defines the early-boot clock topology for the SPEAr1340 SoC. It combines root oscillators, PLL/VCO trees, system and AMBA synthesizers, peripheral synthesizers, and a wide set of device gates and muxes into the `spear1340_clk_init()` initialization routine.

## Important APIs/Data Structures
The key entry point is `void __init spear1340_clk_init(void __iomem *misc_base)`. Important data structures include the PLL, auxiliary, and fractional rate tables; the system/AMBA synthesizer tables; specialized I2S masks; and parent-name arrays such as `sys_parents`, `ahb_parents`, `spdif_*_parents`, and general synth parent sets.

## Control Flow
Initialization is linear: fixed-rate roots are registered first, then PLL/VCO roots, then system/AMBA synthesized clocks and core buses, then peripheral muxes, synthesizers, and gates. Compared with SPEAr1310, this file adds explicit system-clock source selection, video/camera/SPDIF clocks, and more general-purpose synthesized outputs feeding GPU and multimedia blocks.

## Dependencies
The implementation depends on Linux `clkdev`, `linux/clk/spear.h`, the helper constructors declared in `clk.h`, and a caller-provided mapping for the `misc_base` register block. A shared spinlock protects concurrent updates to the main clock-control registers.

## Integration Points
Clkdev aliases bind many clocks directly to device instances such as `e0000000.serial`, `e1000000.clcd`, `b2400000.i2s-play`, `d0000000.spdif-out`, `d0200000.cam0`, and `mali`. The file also integrates synthesized system clocks into core CPU and AHB/APB derivations, making it a central part of overall SoC performance and peripheral timing.

## Risks
As in `spear1310_clock.c`, most registration calls are unchecked, so failure propagation is largely implicit. The richer system-clock selection path means parent ordering and fractional-divider tables must stay aligned with hardware semantics; mistakes there could affect not just peripherals but CPU, AHB, and multimedia subsystems simultaneously.

## Test/Build Signals
This file is selected by `CONFIG_MACH_SPEAR1340` and executes during architecture clock bring-up. Useful signals are correct core-bus rates, clean multimedia and SPDIF clock registration, and successful probing of the many peripherals whose clock names are wired here through `clk_register_clkdev()`.

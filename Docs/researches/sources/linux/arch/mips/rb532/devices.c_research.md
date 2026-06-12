# Research: sources/linux/arch/mips/rb532/devices.c

## Purpose
Describes and registers board devices, memory resources, and firmware-provided properties for the platform. The implementation is organized around entry points like `set_latch_u5`, `get_latch_u5`, `rb532_cmd_ctrl`, `rb532_nand_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `set_latch_u5`, `get_latch_u5`, `rb532_cmd_ctrl`, `rb532_nand_setup`, `plat_setup_devices`, `setup_kmac`. important local structures include `mpmc_device`, `resource`, `korina_device`, `platform_device`, `gpiod_lookup_table`. exported symbols include `set_latch_u5`, `get_latch_u5`. notable register or flag macros include `ETH0_RX_DMA_ADDR`, `ETH0_TX_DMA_ADDR`, `NAND_CHIP_DELAY`.

## Control Flow
Entry into the file is visible through init hooks such as `arch_initcall(plat_setup_devices)`. Initialization creates platform-visible buses or devices, fills in resources or firmware properties, and leaves runtime ownership to the drivers bound against those objects.

## Dependencies
Direct dependencies include `linux/kernel.h`, `linux/export.h`, `linux/hex.h`, `linux/init.h`, `linux/ctype.h`, `linux/string.h`, `linux/platform_device.h`, `linux/mtd/platnand.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `arch_initcall(plat_setup_devices)`; cross-file linkage is provided by exported symbols `set_latch_u5`, `get_latch_u5`.

## Risks
Resource or enumeration errors can misdescribe hardware to generic drivers, leading to probe failures or incorrect runtime bindings. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/kernel.h`, `linux/export.h`, `linux/hex.h`, `linux/init.h`, plus init-hook registration through `arch_initcall(plat_setup_devices)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.

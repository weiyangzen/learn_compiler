# Research: sources/linux/arch/arm/mach-sa1100/generic.c

## Purpose
linux/arch/arm/mach-sa1100/generic.c Author: Nicolas Pitre Code common to all SA11x0 machines.

## Important APIs/Data Structures
- functions: sa11x0_getspeed, sa1100_power_off, sa11x0_restart, sa11x0_register_device, sa11x0_ppc_configure_mcp, sa11x0_register_mcp, sa11x0_register_lcd, sa11x0_register_pcmcia
- data structures: cpufreq_frequency_table, resource, platform_device, fixed_voltage_config, regulator_consumer_supply, regulator_init_data, map_desc
- static tables/arrays: sa11x0_freq_table, sa11x0udc_resources, sa11x0uart1_resources, sa11x0uart3_resources, sa11x0mcp_resources, sa11x0ssp_resources, sa11x0fb_resources, sa1100_rtc_resources
- macros/constants: NR_FREQS

## Control Flow
The main callable path is organized around sa11x0_getspeed, sa1100_power_off, sa11x0_restart, sa11x0_register_device, sa11x0_ppc_configure_mcp. Registration hooks such as sa1100_init connect the file into kernel init or machine-description dispatch. Initialization first establishes static MMIO mappings and only then performs SoC identification or peripheral registration against those virtual addresses. Runtime setup largely consists of constructing static device descriptors and registering them with the relevant platform, I2C, or SPI core.

## Dependencies
- include dependencies: <linux/gpio.h>, <linux/gpio/machine.h>, <linux/module.h>, <linux/kernel.h>, <linux/init.h>, <linux/delay.h>, <linux/dma-mapping.h>, <linux/pm.h>, <linux/cpufreq.h>, <linux/ioport.h>, <linux/platform_device.h>, <linux/reboot.h>
- depends on the platform bus and static device registration model

## Integration Points
- init or machine hooks: sa1100_init
- contributes GPIO lookup mappings that other drivers consume by logical function name

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Boot-time signals include the machine matching correctly, devices probing, and board-specific resources appearing without registration errors.
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.

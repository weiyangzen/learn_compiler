# Research: sources/linux/arch/arm/mach-omap1/gpio16xx.c

## Purpose
OMAP16xx GPIO platform-device registration layer. It registers MPUIO plus four GPIO banks and performs the extra hardware enable and SYSCONFIG setup required by this SoC family.

## Important APIs/Data Structures
- Resource arrays for MPUIO and banks 1-4.
- Shared `omap16xx_gpio_regs` plus `omap16xx_mpuio_regs`, describing register offsets for the generic `omap_gpio` driver.
- `omap16xx_gpio_dev[]`: ordered list of platform devices registered during init.

## Control Flow
- `omap16xx_gpio_init()` enables the GPIO module clock through `ULPD_CAM_CLK_CTRL`, then iterates each platform device.
- For every bank it ioremaps the register space briefly, writes `SYSCONFIG_WORD` to `OMAP1610_GPIO_SYSCONFIG`, unmaps, and finally registers the device.
- The whole path runs as a `postcore_initcall` so later board init can immediately use the GPIO API.

## Dependencies
- Depends on `hardware.h`, `irqs.h`, and `soc.h` in addition to the generic OMAP GPIO platform-data API.
- Serves all 16xx/17xx boards in this subset that refer to labels like `"gpio-32-47"` and `"gpio-48-63"`.

## Integration Points
- Establishes the bank numbering and labels that board lookup tables depend on.
- Provides IRQ resources for the generic GPIO driver, which then feeds IRQ numbers back into board code through `gpiod_to_irq()`.

## Risks
- The explicit module-clock enable through `ULPD_CAM_CLK_CTRL` is easy to miss when refactoring, but essential for GPIO availability.
- Init touches hardware registers before the platform device is fully probed; failures in mapping or registration can leave partial controller state.

## Test/Build Signals
- Build signal is successful postcore registration on 16xx builds.
- Runtime signals are working GPIO descriptors/IRQs across all four banks and successful early board lookups for devices such as touchscreen, CBUS, and CF IRQ lines.

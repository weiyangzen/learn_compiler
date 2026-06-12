# Research: sources/linux/drivers/gpio/gpio-mm-lantiq.c

## Purpose
This driver exposes a 16-bit output-only GPIO latch attached to the Lantiq external bus unit. GPIO state is mirrored in software and written to a special memory address with EBU timing and write-protect handling.

## Important APIs/Data Structures
`struct ltq_mm` stores the gpiochip, mapped latch address, and `u16 shadow` state. `ltq_mm_apply()` programs EBU bus timing, writes the shadow value, and restores write protection under the global `ebu_lock`.

## Control Flow
`ltq_mm_probe()` allocates state, configures a 16-line dynamic-base gpiochip with `direction_output` and `set`, maps the OF MMIO address, initializes the EBU address selection and writes the initial shadow, optionally reads `lantiq,shadow`, and registers the chip. GPIO set updates the shadow bit and calls `ltq_mm_apply()`. Direction output is equivalent to set because the hardware is output-only.

## Dependencies
The driver depends on Lantiq SoC EBU APIs and globals from `<lantiq_soc.h>`, OF matching for `lantiq,gpio-mm`, platform devices, and gpiolib. It registers at `subsys_initcall()` to make latch GPIOs available early.

## Integration Points
The device tree provides the latch memory resource and optional initial `lantiq,shadow` value. The driver manipulates `LTQ_EBU_ADDRSEL1` and `LTQ_EBU_BUSCON1`, so it shares global EBU state with other Lantiq bus users.

## Risks
There is no get or input support. The initial `ltq_mm_save_regs()` writes the default zero shadow before reading the optional `lantiq,shadow` property, so a non-zero DT shadow is not applied until the first set unless this ordering is intentional. Correct operation relies on holding `ebu_lock` around bus timing and write-protect changes.

## Test/Build Signals
Build with Lantiq platform support and gpiolib. Runtime validation should check device-tree binding, latch output state after probe and after first set, correct 16-bit writes on all GPIOs, and absence of conflicts with PCI/MTD or other EBU users.

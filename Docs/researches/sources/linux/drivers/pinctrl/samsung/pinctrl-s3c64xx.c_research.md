# Research: sources/linux/drivers/pinctrl/samsung/pinctrl-s3c64xx.c

## Purpose

This file provides Samsung S3C64xx-specific pinctrl data and external interrupt support for the common Samsung pinctrl driver. It handles the older S3C64xx register layout, GPIO EINT groups, EINT0 wakeup interrupts, pull-value encodings, and the SoC's single controller bank table.

## Important APIs/Data Structures

- Register and field macros define S3C64xx EINT control, mask, pending, service, and wakeup interrupt register layout, including `EINT12CON_REG`, `EINT0CON0_REG`, `SERVICE_REG`, and `EINT_CON_LEN`.
- Bank-type descriptors `bank_type_4bit_off`, `bank_type_4bit_alive`, `bank_type_4bit2_off`, `bank_type_4bit2_alive`, `bank_type_2bit_off`, and `bank_type_2bit_alive` model S3C64xx register widths.
- Bank macros such as `PIN_BANK_4BIT_EINTG`, `PIN_BANK_4BIT2_EINTW`, and `PIN_BANK_2BIT_EINTG` initialize `samsung_pin_bank_data` entries with S3C64xx-specific EINT function values and masks.
- `struct s3c64xx_eint_gpio_data`, `struct s3c64xx_eint0_data`, and `struct s3c64xx_eint0_domain_data` hold IRQ-domain and demux state for GPIO and wakeup EINT paths.
- `s3c64xx_pin_banks0`, `s3c64xx_pin_ctrl`, and exported `s3c64xx_of_data` describe the SoC's one controller instance.

## Control Flow

- The common Samsung driver matches `samsung,s3c64xx-pinctrl` to `s3c64xx_of_data` and copies `s3c64xx_pin_banks0` into runtime bank objects.
- Probe calls `s3c64xx_eint_gpio_init()` through `.eint_gpio_init`; this creates IRQ domains for GPIO EINT banks and installs one chained handler on the controller IRQ.
- `s3c64xx_eint_gpio_irq()` loops on `SERVICE_REG`, decodes group/pin, maps group 1 across two banks, and dispatches to the bank IRQ domain.
- Probe calls `s3c64xx_eint_eint0_init()` through `.eint_wkup_init`; this finds the `samsung,s3c64xx-wakeup-eint` child node, maps four parent wakeup IRQs, installs range-specific demux handlers, and creates wakeup IRQ domains for EINT0-capable banks.
- `s3c64xx_gpio_irq_set_type()` and `s3c64xx_eint0_irq_set_type()` translate Linux IRQ trigger types to hardware trigger encodings, update EINT control registers, choose the edge/level handler, and configure the pin function as EINT.

## Dependencies

- Includes the common Samsung pinctrl header for bank, controller, and driver-data structures.
- Uses Linux IRQ domains, chained IRQ handlers, OF interrupt parsing, spinlocks, and core IRQ APIs.
- Integrates with `pinctrl-samsung.c` for probe, pinctrl/gpio registration, DT parsing, and suspend/resume state saving.

## Integration Points

- The common OF match table includes `s3c64xx_of_data` when `CONFIG_PINCTRL_S3C64XX` is enabled.
- `s3c64xx_pud_value_init()` plugs into the common driver's pull-up/down configuration path so gpiolib bias requests use S3C64xx encodings.
- `samsung_gpio_to_irq()` uses the per-bank IRQ domains created by this file to expose GPIO and wakeup EINTs to consumers.
- The bank `eint_mask` fields define which pins can be mapped as interrupts, and the IRQ-domain map callbacks reject unsupported pins.

## Risks

- S3C64xx has nonuniform bank register widths and some 4-bit banks with two CON registers; `s3c64xx_irq_set_function()` must select the correct register half.
- GPIO EINT group 1 spans two banks, making service-register demux sensitive to pin number adjustment.
- Wakeup EINT mapping stores domains and pin indexes in fixed arrays indexed by hardware EINT number; incorrect `eint_offset` or mask values can dispatch to the wrong bank.
- The chained handlers call `BUG_ON(ret)` if an unmasked interrupt has no mapping, so bad masks or DT IRQ descriptions can turn configuration mistakes into hard failures.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_S3C64XX` should compile this file and satisfy the `s3c64xx_of_data` extern in `pinctrl-samsung.h`.
- Probe signal: a valid controller IRQ is required for GPIO EINT setup, and the wakeup path requires a `samsung,s3c64xx-wakeup-eint` child node with four parent IRQs.
- Runtime signal: GPIO-to-IRQ should work only for pins included in each bank's EINT mask; unsupported pins should fail IRQ-domain mapping.
- Interrupt signal: changing IRQ trigger types should program the proper EINT0 or EINT group control registers and select edge versus level flow handlers.

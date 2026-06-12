# Research: sources/linux/drivers/gpio/gpio-tps65910.c

## Purpose
This driver exposes GPIOs on TI TPS65910/TPS65911 PMICs. It supports input/output direction, output set, status get, optional fixed GPIO base, and Device Tree configuration of GPIO sleep behavior.

## Important APIs/Data Structures
`struct tps65910_gpio` stores the gpiochip and parent `struct tps65910`. The probe selects `TPS65910_NUM_GPIO` or `TPS65911_NUM_GPIO` based on chip ID. `tps65910_parse_dt_for_gpio()` fills `struct tps65910_board` sleep-control data from `ti,en-gpio-sleep`.

## Control Flow
Probe inherits the parent firmware node, allocates state, chooses the GPIO count, fills callbacks, picks fixed or dynamic base, parses DT data if platform data is absent, programs `GPIO_SLEEP_MASK` bits where requested, and registers the gpiochip. Direction output sets the initial value using `GPIO_SET_MASK`, then sets `GPIO_CFG_MASK`; direction input clears the config bit.

## Dependencies
It depends on the TPS65910 MFD, regmap, I2C client metadata, optional OF parsing, platform devices, and gpiolib.

## Integration Points
The platform driver `tps65910-gpio` is registered at `subsys_initcall` and is created by the PMIC MFD. It consumes parent platform data or DT data and presents a sleepable gpiochip.

## Risks
`tps65910_gpio_get()` ignores the return value from `regmap_read()`, so failed reads may use an undefined `val`. DT parsing assumes `tps65910->of_plat_data` is already allocated. Sleep configuration warnings are non-fatal.

## Test/Build Signals
Build requires the TPS65910 MFD header and regmap. Runtime tests should cover both chip IDs, direction transitions, output readback, DT `ti,en-gpio-sleep`, and regmap read/write error handling.

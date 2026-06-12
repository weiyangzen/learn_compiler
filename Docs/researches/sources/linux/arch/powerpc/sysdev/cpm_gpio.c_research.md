# Research: sources/linux/arch/powerpc/sysdev/cpm_gpio.c

## Purpose
Wraps CPM GPIO bank support in an OF platform driver that dispatches each compatible bank node to the correct bank-specific gpiochip constructor.

## Important APIs/Data Structures
`cpm_gpio_probe()` looks up a function pointer from OF match data and invokes it. `cpm_gpio_match[]` maps CPM1/CPM2 compatible strings to `cpm1_gpiochip_add16()`, `cpm1_gpiochip_add32()`, or `cpm2_gpiochip_add32()`. The platform driver is `cpm_gpio_driver`.

## Control Flow
At `arch_initcall` time `cpm_gpio_init()` registers the platform driver. When a matching OF node appears, `cpm_gpio_probe()` fetches the associated add-function and uses it to register the GPIO bank. Unsupported nodes return `-ENODEV`.

## Dependencies
Depends on platform bus, OF matching, and the CPM1/CPM2 gpiochip helpers declared in CPM headers.

## Integration Points
Bridges static OF descriptions of CPM GPIO banks to the reusable gpiochip implementations in `cpm_common.c` and CPM1 support code.

## Risks
The driver is only as correct as its OF match table; a wrong compatible-to-constructor mapping would produce incorrect register layout handling. There is no remove path because registration is intended to be simple and permanent.

## Test/Build Signals
Build is gated by CPM/8xx GPIO support. Runtime validation is successful platform-driver binding for each bank node and visible GPIO chips with correct pin counts/layout.

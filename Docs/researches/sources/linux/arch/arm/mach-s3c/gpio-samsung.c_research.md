# Research: sources/linux/arch/arm/mach-s3c/gpio-samsung.c

## Purpose
Implements the Samsung GPIO subsystem on top of gpiolib, including pin configuration, pull control, bank registration, GPIO reads/writes, and GPIO-to-IRQ mapping.

## Important APIs/Data Structures
- Low-level per-bank helpers: `samsung_gpio_setpull_updown()`, `samsung_gpio_getpull_updown()`, `samsung_gpio_setcfg_2bit()`, `samsung_gpio_getcfg_2bit()`, `samsung_gpio_setcfg_4bit()`, and `samsung_gpio_getcfg_4bit()`.
- Registration/config scaffolding: `samsung_gpiolib_set_cfg()`, `samsung_gpiolib_add()`, and the `samsung_gpio_cfgs[]` table.
- Gpiolib callbacks: `samsung_gpiolib_*_input/output`, `samsung_gpiolib_set()`, `samsung_gpiolib_get()`, and `samsung_gpiolib_to_irq()`.
- Public exported APIs: `s3c_gpio_cfgpin()`, `s3c_gpio_cfgpin_range()`, `s3c_gpio_cfgall_range()`, and `s3c_gpio_setpull()`.
- `samsung_gpiolib_init()` is the initcall that registers the SoC’s GPIO banks.

## Control Flow
Early init checks DT-vs-legacy expectations and the detected CPU family, fills any missing config callbacks, then registers the bank descriptors with gpiolib. Runtime callers either go through gpiolib for ordinary GPIO direction/value operations or through the exported `s3c_gpio_*` helpers for pinmux/pull changes. Those helpers locate the owning bank, lock it, and dispatch to the correct 2-bit or 4-bit register layout implementation.

## Dependencies
Depends on gpiolib, IRQ core, MMIO access, OF presence checks, Samsung CPU detection, local GPIO numbering/config headers, and optional PM helpers.

## Integration Points
This file is the implementation behind nearly all Samsung GPIO use in the directory, including audio setup, board pinmux, keypad, MMC, and other platform devices.

## Risks
The file has to support multiple register encodings and both generic GPIO and alternate-function pinmux behavior. Wrong bank descriptors, IRQ mapping math, or locking around shared config registers can break large parts of the platform.

## Test/Build Signals
Built under `CONFIG_GPIO_SAMSUNG` and initialized with `samsung_gpiolib_init`. Runtime signals are successful GPIO chip registration, correct pinmux changes through exported helpers, and valid IRQ translation for external-interrupt pins.

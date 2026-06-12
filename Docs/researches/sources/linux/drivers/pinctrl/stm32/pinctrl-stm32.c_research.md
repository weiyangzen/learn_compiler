# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32.c

## Purpose
This is the shared STM32 pinctrl core. It registers SoC-provided pin descriptions, builds one group per pin, manages GPIO banks, applies pinmux and pinconf settings, supports hierarchical GPIO IRQ domains, handles security/RIF access checks, and restores GPIO state across suspend/resume.

## Important APIs/Data Structures
`struct stm32_pinctrl` is the top-level device state: pinctrl descriptor/device, groups, GPIO banks, clocks, match data, IRQ parent domain, syscon regmap fields for IRQ muxing, optional hwspinlock, pins, package ID, and IRQ mux ownership map.

`struct stm32_gpio_bank` stores one bank's MMIO base, reset, gpio chip, range, IRQ domain, bank numbers, backup state, per-line IRQ type, and flags for secure, IO-sync, and RIF control. `struct stm32_pinctrl_group` maps a group name to one pin and cached config. `struct stm32_pin_backup` stores mode, alt, bias, speed, drive, value, advanced config, and skew delay.

Exported entry points are `stm32_pctl_probe()`, `stm32_pinctrl_suspend()`, and `stm32_pinctrl_resume()`.

## Control Flow
`stm32_pctl_probe()` gets match data, allocates state, discovers an optional parent IRQ domain, requests an optional hwspinlock, reads optional package data, creates the filtered pin table, builds one-pin groups, configures IRQ mux regmap fields if interrupts exist, registers pinctrl, counts GPIO bank nodes, gets bank resets/clocks, enables clocks, and registers each bank.

DT mapping walks subnodes containing `pinmux` cells. Each cell encodes pin number and function. The core validates the function against the SoC pin description, adds a mux map, and adds a config map when generic pinconf properties are present.

Pinmux writes MODER and AFR registers with bank locks and optional hardware spinlock. GPIO APIs request/free pins, set/get values, configure direction, and map GPIOs to IRQs. Pinconf applies drive type, slew rate, bias, output level, skew delay, and STM32 custom `st,io-sync`.

IRQ support creates a hierarchical domain per bank, allocates parent IRQs, programs the syscfg IRQ mux, tracks shared line ownership, and emulates level interrupts by retriggering parent edge IRQs when the level remains active.

Suspend disables bank clocks. Resume re-enables clocks and restores registers for requested GPIO/IRQ pins from backup state.

## Dependencies
The core depends on SoC match data from files using `pinctrl-stm32.h`, OF/fwnode GPIO bank nodes, pinctrl and pinconf generic helpers, gpiolib, hierarchical irqdomain APIs, syscon/regmap fields, clocks, resets, optional hwspinlock, and MMIO accessors.

## Integration Points
SoC-specific platform drivers call `stm32_pctl_probe()` and provide `struct stm32_pinctrl_match_data`. Device tree supplies pinmux states, GPIO bank child nodes, `gpio-ranges`, optional `st,syscfg` for IRQ muxing, optional `st,package`, and bank properties such as `st,bank-name` and `st,bank-ioport`.

## Risks
The implementation spans multiple subsystems, so ordering is sensitive: pinctrl registration happens before bank registration, but pinconf later requires GPIO ranges. RIF/security checks can make lines invalid or inaccessible at request/config time. IRQ mux lines are shared across banks and tracked by a bitmap; leaks or mismatched frees can block later users. Resume only restores pins that are GPIO-owned or IRQ lines, not every possible pin state.

## Test/Build Signals
Build with each STM32 SoC selector that uses this core. Runtime signals include "Pinctrl STM32 initialized", one log per bank added, valid GPIO names/ranges, successful pinctrl state application, and no deferred IRQ-domain/syscfg failures. Tests should cover GPIO request/free, pinmux alternate modes, bias/drive/slew/skew/io-sync pinconf, hierarchical IRQ allocation for all 16 lines, security/RIF invalid-mask handling, and suspend/resume restore.

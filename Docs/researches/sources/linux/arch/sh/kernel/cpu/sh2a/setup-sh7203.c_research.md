# Research: sources/linux/arch/sh/kernel/cpu/sh2a/setup-sh7203.c

## Purpose
This file provides platform setup for SH7203, and conditionally SH7263-specific interrupt entries, by defining the interrupt controller description plus built-in SCIF, CMT, MTU2, and RTC devices.

## Important APIs/data structures
- `vectors`, `groups`, `prio_registers`, `mask_registers`: SH7203 interrupt metadata, with extra conditional vector entries guarded by `CONFIG_CPU_SUBTYPE_SH7263`.
- `scif0_device` through `scif3_device`: serial platform devices with SCI port metadata.
- `cmt_device`, `mtu2_device`, `rtc_device`: timer and RTC platform devices used by generic SH drivers.
- `intc_desc`: declared via `DECLARE_INTC_DESC("sh7203", ...)` for IRQ registration.

## Control flow
- Static interrupt tables define source-to-vector mapping and priority/mask register programming.
- `sh7203_devices_setup()` registers the normal device list at `arch_initcall()` time.
- `plat_irq_setup()` installs the interrupt controller with `register_intc_controller()`.
- `plat_early_device_setup()` exposes a smaller early-device subset to support early serial and timer use.

## Dependencies
- Platform-device support, SH SCI metadata, SH timer definitions, and early-platform hooks.
- Conditional dependence on SH7263 configuration for the extra ROMDEC/SDHI/SRC/IEBI vector entries.
- Hard-coded MMIO ranges and IRQ numbers matched to the SH7203/SH7263 integration manual.

## Integration points
- SCI, CMT, MTU2, and RTC subsystem drivers probe against the devices created here.
- The SH IRQ framework consumes `intc_desc` during machine IRQ setup.
- Early console/clockevent setup depends on `plat_early_device_setup()` publishing the right subset.

## Risks
- The mixed SH7203/SH7263 handling makes variant-specific mistakes possible if Kconfig and silicon do not match.
- Static IRQ tables provide no runtime validation, so a bad vector assignment can fail silently.
- Device registration order is fixed; any dependency on earlier clock or pin setup must be satisfied elsewhere.

## Test/build signals
- Build signal is successful preprocessing in both plain SH7203 and `CONFIG_CPU_SUBTYPE_SH7263` configurations.
- Boot signals include working early serial, CMT timer registration, and interrupt delivery through the declared INTC descriptor.
- Missing device probes or silent timer/RTC failures are likely regression indicators.


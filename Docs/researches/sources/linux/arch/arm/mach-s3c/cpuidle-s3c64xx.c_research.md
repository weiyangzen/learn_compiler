# Research: sources/linux/arch/arm/mach-s3c/cpuidle-s3c64xx.c

## Purpose
Registers the minimal cpuidle backend for S3C64XX systems, exposing a single WFI-based idle state.

## Important APIs/Data Structures
- `s3c64xx_enter_idle()` programs `S3C64XX_PWR_CFG` for idle-on-WFI and then calls `cpu_do_idle()`.
- `s3c64xx_cpuidle_driver` defines one state named `IDLE` with trivial latency/residency.
- `s3c64xx_init_cpuidle()` registers the driver when `soc_is_s3c64xx()` is true.

## Control Flow
At device-init time the file checks the detected CPU family and registers the cpuidle driver. When the kernel chooses the idle state, the entry callback writes the power configuration register, executes WFI through `cpu_do_idle()`, and returns the selected state index.

## Dependencies
Depends on generic cpuidle infrastructure, the S3C64XX power-register definitions, and CPU-family predicates from `cpu.h`.

## Integration Points
This file plugs into the generic cpuidle core and uses the local CPU-detection layer to keep itself limited to S3C64XX hardware.

## Risks
Only one shallow idle state is offered, but even that requires the correct `PWRCFG` value. Wrong register bits could hang the CPU on idle entry.

## Test/Build Signals
Built under `CONFIG_CPU_IDLE` and registered via `device_initcall`. Runtime signals are a visible `s3c64xx_cpuidle` driver and stable idle behavior.

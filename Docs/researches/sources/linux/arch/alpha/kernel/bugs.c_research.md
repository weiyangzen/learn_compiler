# Research: sources/linux/arch/alpha/kernel/bugs.c

## Purpose
Reports Alpha CPU errata- and capability-related warnings during boot, especially around EV6-class behavior.

## Important APIs/Data Structures
- Key callable entry points: `cpu_is_ev6_or_later, cpu_show_meltdown, cpu_show_spectre_v1, cpu_show_spectre_v2`.
- Important data structures: `percpu_struct, device_attribute`.

## Control Flow
- Primary runtime entry points are `cpu_is_ev6_or_later, cpu_show_meltdown, cpu_show_spectre_v1, cpu_show_spectre_v2`; boot or subsystem code calls these to initialize or service the platform.

## Dependencies
- Includes `asm/hwrpb.h`.
- Includes `linux/device.h`.
- Includes `linux/cpu.h`.

## Integration Points
- Integration happens through normal inclusion or linkage from Alpha architecture code.

## Risks
- Callers rely on low-level helpers like `cpu_is_ev6_or_later, cpu_show_meltdown, cpu_show_spectre_v1` behaving exactly as documented by Alpha conventions.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.

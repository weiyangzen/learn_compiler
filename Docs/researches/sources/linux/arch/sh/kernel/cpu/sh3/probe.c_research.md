# Research: sources/linux/arch/sh/kernel/cpu/sh3/probe.c

## Purpose
This file identifies the running SH-3 CPU subtype and populates `boot_cpu_data` cache geometry, feature flags, and family/type metadata accordingly.

## Important APIs/data structures
- `cpu_probe()`: the only exported routine in the file.
- `boot_cpu_data`: global CPU descriptor updated with cache sizes, associativity, and capability flags.
- CPU type assignments such as `CPU_SH7708`, `CPU_SH7729`, `CPU_SH7710`, `CPU_SH7721`, and `CPU_SH7705`.

## Control flow
- `cpu_probe()` initializes default dcache geometry and line size.
- It switches on `__raw_readw(CCN_PRR)` to identify the CPU subtype and patch cache parameters or flags for individual variants.
- After subtype selection, it marks combined I/D cache behavior and mirrors dcache geometry into `icache`.
- Finally it sets `boot_cpu_data.family = CPU_FAMILY_SH3`.

## Dependencies
- Hardware PRR register access via raw I/O.
- Global CPU metadata definitions in the SH architecture core.
- Assumes SH-3 variants share enough cache structure for the default initialization path to make sense.

## Integration points
- Runs very early in CPU bring-up and feeds later cache/MMU, feature, and driver decisions.
- Other code branches on `boot_cpu_data.type`, `family`, and cache fields populated here.
- Platform setup files for individual SH-3 variants rely on probe-time subtype identification being correct.

## Risks
- Misidentifying PRR values can misconfigure cache geometry and feature flags system-wide.
- The switch handles several close variants with subtle differences, so maintenance requires careful hardware matching.
- Errors here can cause downstream failures far from probe time, especially in cache handling.

## Test/build signals
- Build signal is simple compilation of `cpu_probe()` and its register references.
- Runtime validation is correct CPU type reporting plus stable cache behavior on each supported SH-3 subtype.
- Cache/MMU anomalies or wrong subtype strings are likely symptoms of probe regressions.


# Research: sources/linux/arch/sh/kernel/cpu/sh4/probe.c

## Purpose
This file probes SH-4 and SH-4A CPUs, identifies the exact subtype from PVR/PRR values, sets feature flags, and computes L1/L2 cache geometry in `boot_cpu_data`.

## Important APIs/data structures
- `cpu_probe()`: the central probe routine.
- `sizes[16]`: lookup table used to convert cache-size fields into byte counts.
- `boot_cpu_data`: populated with CPU family, type, cut revision, feature flags, and cache descriptors.
- Feature bits include `CPU_HAS_FPU`, `CPU_HAS_PERF_COUNTER`, `CPU_HAS_L2_CACHE`, `CPU_HAS_DSP`, and others.

## Control flow
- `cpu_probe()` seeds default icache/dcache geometry and revision fields.
- It reads PVR/PRR, first splitting SH-4A-like versus SH-4-like families and assigning shared feature flags.
- Nested switches map specific PVR/PRR combinations to exact CPU types such as SH7750, SH7723, SH7724, SH7757, SH7734, or SHX3.
- After subtype selection it recomputes cache associativity and set counts from CCR-derived size encodings.
- If L2 cache is present, it also fills `boot_cpu_data.scache` fields.

## Dependencies
- Raw access to PVR, PRR, and cache control registers.
- Global CPU metadata structures used across the architecture.
- Upstream code consuming `boot_cpu_data.flags`, `type`, and cache geometry.

## Integration points
- Feeds later decisions in perf, clock, cache, MMU, and platform setup code.
- The SH7750 PMU backend depends on `CPU_HAS_PERF_COUNTER` from this probe path.
- SH4A clock and setup files are selected by config, but runtime feature differences still flow from this file.

## Risks
- The PVR/PRR switch is large and variant-dense; one bad case label can misidentify a CPU generation.
- Cache geometry bugs can cause severe memory-system failures far from probe time.
- Several CPUs share PVR values and are disambiguated by PRR, so partial probe changes are high risk.

## Test/build signals
- Build signal is simple compilation, but runtime validation is critical across many CPUs.
- Correct `/proc/cpuinfo`-style reporting, stable cache behavior, and proper feature enablement are key signals.
- Perf, FPU, or L2-cache regressions can all originate from mis-set probe flags here.


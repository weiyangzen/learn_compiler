# Research: sources/linux/arch/sh/kernel/cpu/sh2/probe.c

## Purpose
Probes CPU subtype and cache capabilities for this SH family and writes the results into `boot_cpu_data`.

## Important APIs/Data Structures
- Function `scan_cache()`.
- Function `cpu_probe()`.

## Control Flow
The function writes known cache geometry and feature bits into `boot_cpu_data`, with family-specific branches controlled by the selected CPU subtype and optional J2 device-tree cache probing.

## Dependencies
- Includes <linux/init.h>
- Includes <linux/of_fdt.h>
- Includes <linux/smp.h>
- Includes <linux/io.h>
- Includes <asm/processor.h>
- Includes <asm/cache.h>

## Integration Points
- Feeds `boot_cpu_data`, which later drives cache, procfs, and ABI reporting code.

## Risks
This code operates close to SH hardware and boot sequencing, so incorrect register values or ordering bugs tend to fail early and non-locally.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.

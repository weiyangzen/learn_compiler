# Research: sources/linux/arch/arm/mach-s3c/cpu.c

## Purpose
Reads and reports the Samsung CPU ID for S3C64XX-class systems, including the special access path required by S3C6400.

## Important APIs/Data Structures
- Global `unsigned long samsung_cpu_id` stores the detected CPU ID.
- `s3c64xx_init_cpu()` reads the normal ID register, falls back to the alternate S3C6400 sequence, logs the ID, and emits a deprecation warning.

## Control Flow
The function first reads the standard system-controller ID location. If the value is zero, it performs the S3C6400-specific write-then-read sequence at the alternate address. It then logs the final ID and the platform deprecation message.

## Dependencies
Depends on `map-base.h` for `S3C_VA_SYS`, relaxed MMIO accessors, and the declaration contract in `cpu.h`.

## Integration Points
Called from higher-level Samsung machine init code to populate the CPU-family predicates used elsewhere in the directory.

## Risks
This is a small but foundational probe. If the ID read path fails, the rest of the S3C conditional logic can misclassify the SoC.

## Test/Build Signals
Runtime signals are a sensible `Samsung CPU ID` log line and correct operation of `soc_is_s3c6400()` / `soc_is_s3c6410()` call sites.

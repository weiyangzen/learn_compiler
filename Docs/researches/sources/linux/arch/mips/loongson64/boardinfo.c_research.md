# Research: sources/linux/arch/mips/loongson64/boardinfo.c

## Purpose
- Publishes firmware-derived board and BIOS metadata through sysfs under `/sys/firmware/lefi/boardinfo`.

## Important APIs/Data Structures
- `boardinfo_show()` formats manufacturer, board name, BIOS vendor, BIOS version, and release date using global firmware structures `eboard`, `einter`, and `especial`.
- `boardinfo_init()` creates a `lefi` kobject beneath `firmware_kobj` and registers the read-only attribute.

## Control Flow
- The late initcall creates the firmware kobject, then `boardinfo_show()` splits dash-separated strings with `strsep()` when userspace reads the attribute.

## Dependencies
- Depends on the globals filled by `loongson64/env.c` from LEFI boot parameters and on sysfs/kobject infrastructure.

## Integration Points
- Only meaningful on LEFI firmware boots where `env.c` has already decoded the boot tables.

## Risks
- If firmware strings are malformed or globals are unset, the sysfs output can become misleading even though the code still builds.

## Test/Build Signals
- Requires `CONFIG_SYSFS`; runtime validation is that the sysfs node exists and reports coherent board information.

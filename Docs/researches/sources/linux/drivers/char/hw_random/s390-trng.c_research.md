# Research: sources/linux/drivers/char/hw_random/s390-trng.c

## Purpose
Exposes the s390 CPACF TRNG in two ways: as a misc character device `/dev/trng` for raw userspace reads and as a kernel hwrng provider. It also maintains byte counters and optional debug tracing.

## Important APIs/Data Structures
- Global counters `trng_dev_counter` and `trng_hwrng_counter`.
- Misc-device side: `trng_open()`, `trng_read()`, sysfs `byte_counter`.
- Hwrng side: `_trng_hwrng_read()`, `trng_hwrng_data_read()`, `trng_hwrng_read()`, `struct hwrng trng_hwrng_dev`.
- Debug support: `debug_info_t *debug_info` and macros `DEBUG_DBG/INFO/WARN/ERR`.

## Control Flow
- `trng_init()` registers debugfs-like s390 debug hooks, checks CPACF TRNG subfunction availability, registers the misc device, then registers the hwrng.
- `/dev/trng` reads fetch entropy pagewise with `cpacf_trng()`, handle rescheduling/signals, copy to userspace, and update counters.
- Hwrng reads directly invoke `cpacf_trng()` into caller buffers and count bytes.
- Exit unregisters hwrng, misc device, and debug hooks.

## Dependencies
- s390 CPU feature gating and CPACF helpers.
- Miscdevice, sysfs attribute groups, hwrng core, debug facility, and `s390_arch_random_counter`.

## Integration Points
- `module_cpu_feature_match(S390_CPU_FEATURE_MSA, trng_init)` ties activation to CPU capability.
- Presents both `/dev/trng` and hwrng interfaces simultaneously.

## Risks
- `/dev/trng` path can allocate a page per large read and loops until completion, so it is more powerful but also more exposed than a pure hwrng device.
- Error handling is minimal around `cpacf_trng()` itself because the instruction interface does not report detailed failures here.
- Debug hooks are always initialized when the module loads successfully.

## Test/Build Signals
- Positive signals include successful misc registration and visible sysfs `byte_counter`.
- If CPACF TRNG is unavailable, init returns `-ENODEV` early.

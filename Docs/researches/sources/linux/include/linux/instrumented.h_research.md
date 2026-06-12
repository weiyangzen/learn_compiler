# Research: sources/linux/include/linux/instrumented.h

## Purpose
Provides explicit memory-access instrumentation wrappers for code paths the compiler cannot automatically instrument.

## Important APIs/Data Structures
Inline helpers instrument regular, atomic, copy_to_user, copy_from_user, memcpy, get_user, and put_user style accesses using KASAN, KCSAN, KMSAN, and optional atomic-alignment checks.

Representative macros/constants: `instrument_get_user`, `instrument_put_user`.
Representative prototypes/inlines: `kasan_check_read(v, size);`; `kcsan_check_read(v, size);`; `kasan_check_write(v, size);`; `kcsan_check_write(v, size);`; `kcsan_check_read_write(v, size);`; `mask &= sizeof(struct { long x; } __aligned_largest) - 1;`; `WARN_ON_ONCE((unsigned long)v & mask);`; `kcsan_check_atomic_read(v, size);`; `instrument_atomic_check_alignment(v, size);`; `kcsan_check_atomic_write(v, size);`.

## Control Flow
Custom accessors call the before/after helpers around real memory operations so sanitizers receive equivalent visibility to compiler-instrumented code.

## Dependencies
- Direct includes: `linux/bug.h`, `linux/compiler.h`, `linux/kasan-checks.h`, `linux/kcsan-checks.h`, `linux/kmsan-checks.h`, `linux/types.h`.
- Configuration gates observed: `CONFIG_DEBUG_ATOMIC`, `CONFIG_DEBUG_ATOMIC_LARGEST_ALIGN`.

## Integration Points
Sits between low-level memory/usercopy routines and sanitizer check APIs.

## Risks
Instrumentation must be placed on the correct side of the access. Incorrect `left` byte counts or sizes can poison/unpoison the wrong range or miss races.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.

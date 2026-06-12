# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/timer/gk20a.c

## Purpose
Provides the GK20A timer constructor using NV04-style timer callbacks.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `gk20a_timer_new`.
- Static tables/objects visible in this file: `gk20a_timer`.
- Struct types referenced: `nvkm_timer_func`, `nvkm_device`, `nvkm_timer`.

## Control Flow
- Constructors such as `gk20a_timer_new` choose a `nvkm_timer_func` table and optional register initialization list.
- Hardware alarm flow goes through NV04-style callbacks for read, time set, alarm init/fini, and interrupt dispatch unless a generation overrides them.

## Dependencies
- Includes visible in this file: `priv.h`.
- Depends on Nouveau timer subdevice contracts, register constants, spinlocks/list handling, and hardware alarm callbacks.

## Integration Points
- Integrates with Nouveau subdevices that need monotonic hardware time, sleep/wait helpers, or scheduled alarms.
- Generation files provide register-level callbacks consumed by the common timer core.

## Risks
- Timer code sits under waits, alarms, and interrupt scheduling; counter wrap, wrong compare programming, or missed locking can deadlock higher-level initialization.
- Register constants and generation-specific init sequences must match hardware, because failures may appear as unrelated subdevice timeouts.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for timer operations without timeout, fault, or warning logs.

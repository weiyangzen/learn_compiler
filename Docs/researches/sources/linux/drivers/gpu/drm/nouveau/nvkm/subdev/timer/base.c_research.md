# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/timer/base.c

## Purpose
Implements the common Nouveau timer subdevice: wait helpers, time reads, alarm scheduling, interrupt finalization, and construction.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_timer_wait_init`, `nvkm_timer_read`, `nvkm_timer_alarm_trigger`, `nvkm_timer_alarm`, `list_for_each_entry`, `nvkm_timer_intr`, `nvkm_timer_fini`, `nvkm_timer_init`, `nvkm_timer_dtor`, `nvkm_timer_new_`.
- Static tables/objects visible in this file: `nvkm_timer`.
- Struct types referenced: `nvkm_timer_wait`, `nvkm_subdev`, `nvkm_device`, `nvkm_timer`, `nvkm_alarm`, `nvkm_subdev_func`, `nvkm_timer_func`.

## Control Flow
- The common wait helpers compare timer reads against deadlines, while alarm helpers maintain a sorted alarm list and program hardware for the next expiration.
- Interrupt completion triggers expired alarms and reprograms hardware if more alarms remain.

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

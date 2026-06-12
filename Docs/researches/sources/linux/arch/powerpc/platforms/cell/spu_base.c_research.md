# Research: sources/linux/arch/powerpc/platforms/cell/spu_base.c

## Purpose
- Implements low-level Cell SPU platform bring-up and shared hardware services outside `spufs`.
- Owns global SPU discovery state, interrupt registration, SLB/TLB fault assist, sysfs device exposure, and shutdown/crash hooks.

## Important APIs/Data Structures
- `spu_management_ops` and `spu_priv1_ops`: exported platform hooks filled by lower-level SPU management code.
- `cbe_spu_info[MAX_NUMNODES]`: exported per-node inventory used heavily by `sched.c` and `inode.c`.
- `spu_full_list`, `spu_full_list_lock`, `spu_full_list_mutex`: global list of all physical SPUs, with separate spin/mutex rules for IRQ and sleepable users.
- Exported helpers: `spu_invalidate_slbs()`, `spu_associate_mm()`, `spu_setup_kernel_slbs()`, `spu_init_channels()`, and sysfs attribute helpers.

## Control Flow
- `init_spu_base()` initializes node lists, registers the `spu` bus, enumerates hardware through `spu_enumerate_spus(create_spu)`, attaches the `stat` sysfs attribute, registers syscore shutdown, and initializes affinity support.
- `create_spu()` allocates a `struct spu`, assigns a global number, calls `spu_create_spu()`, sets up MFC state, requests class 0/1/2 IRQs, registers the device, and links it into per-node plus global lists.
- Class 0/1/2 IRQ handlers gather hardware status under `spu->register_lock`, translate some class-1 faults inline, then dispatch to callbacks that `sched.c` installs when a context is bound.
- `spu_flush_all_slbs()` and `spu_associate_mm()` coordinate MM ownership so MM changes can invalidate SPU-side SLB state across all hardware SPUs.

## Dependencies
- Pulls in external SPU register helpers from `<asm/spu.h>`, `<asm/spu_priv1.h>`, and `<asm/spu_csa.h>`.
- Uses `hash_page()` and PowerPC MMU helpers for class-1 storage fault handling.
- Depends on platform callbacks such as `spu_create_spu()`, `spu_destroy_spu()`, and `spu_enumerate_spus()` provided outside this subset.

## Integration Points
- `sched.c` consumes `cbe_spu_info`, binds contexts to `struct spu`, and relies on the IRQ callback fields populated here.
- `inode.c` checks `spu_management_ops` before allowing `spufs` mounts or context creation.
- `run.c` and `fault.c` observe class-0/class-1 data copied into `struct spu_context` via the stop callback path.
- Crash handling records SPU register snapshots for kexec if `CONFIG_KEXEC_CORE` is enabled.

## Risks
- Locking is subtle: list mutations require both the mutex and spinlock, while IRQ handlers and MM paths touch overlapping fields.
- Class-1 fault handling mixes inline kernel hash faults with deferred process-context faults; mistakes here can leave DMA stalled or signal the wrong failure.
- `CRASH_NUM_SPUS` is a fixed upper bound with a warning path if hardware count exceeds it.

## Test/Build Signals
- Built as part of the Cell platform code, not through `spufs/Makefile`.
- Exports multiple GPL symbols, indicating it is a foundational service layer for the rest of the SPU stack.
- Presence of `device_initcall(init_spu_base)` and sysfs `stat` output are runtime signals that enumeration succeeded.

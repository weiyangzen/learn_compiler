# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-common.h

## Purpose
`mali-c55-common.h` is the shared internal header for the Mali-C55 ISP driver. It defines constants, entity structures, buffer wrappers, global driver state, configuration context state, enums for pads/devices/routes, and cross-file function prototypes.

## Important APIs/Data Structures
- Global geometry constants define minimum, maximum, and default dimensions and default media-bus format.
- Entity structures include `mali_c55_tpg`, `mali_c55_isp`, `mali_c55_resizer`, `mali_c55_cap_dev`, `mali_c55_stats`, and `mali_c55_params`.
- Buffer wrappers include `mali_c55_buffer`, `mali_c55_stats_buf`, and `mali_c55_params_buf`.
- `struct mali_c55_context` stores a shadow register configuration space protected by a spinlock.
- `struct mali_c55` owns device resources, clocks/resets, media/V4L2 devices, async notifier, all sub-entities, the active config context, capabilities, and next ping/pong config id.
- Prototypes expose register access, entity registration, buffer progression, ISP events, format lookup, pipeline readiness, stats filling, and params programming.

## Control Flow
All Mali-C55 implementation files include this header to share the same object model. Core probing allocates one `struct mali_c55`, then registration helpers initialize the embedded entity structures. Streaming and IRQ paths use the prototypes to call across component files without circular includes: capture handles DMA buffers, params writes shadow registers, stats reads hardware results, ISP queues SOF events, and resizers program crop/scale state.

## Dependencies
The header includes Linux clock, IO, list, mutex, reset, spinlock, and videodev headers plus media controller, V4L2 async/control/device/subdev, and videobuf2 headers. It assumes UAPI media-bus and V4L2 format constants from those includes.

## Integration Points
- Shared by all Mali-C55 `.c` files in this work item.
- Connects kbuild's single `mali-c55.o` object into a cohesive driver with internal cross-object symbols.
- Exposes the internal register shadow API used by params, TPG, ISP, capture, and resizer code.

## Risks
- Because the global `struct mali_c55` embeds every entity, initialization and cleanup ordering must be consistent across all component files.
- Locking is split across mutexes and spinlocks; callers must know whether they are manipulating vb2 queues, shadow registers, or active processing lists.
- The prototype `mali_c55_isp_fmt_next()` is declared but no matching definition appeared in the listed `mali-c55-isp.c`; if no definition exists elsewhere, it is dead or stale API.
- Shadow context writes assume config-space addresses are valid and offset from `MALI_C55_REG_CONFIG_SPACES_OFFSET`.

## Test/Build Signals
No build was run for this report. The main compile signal is that all prototypes resolve in the linked `mali-c55.o`. Runtime signals include successful media graph registration, queue startup across all embedded entities, and interrupt-time cross-calls between core, capture, params, and stats.

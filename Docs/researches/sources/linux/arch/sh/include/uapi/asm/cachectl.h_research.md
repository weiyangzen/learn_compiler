# Research: sources/linux/arch/sh/include/uapi/asm/cachectl.h

## Purpose
Defines part of the SH userspace ABI surface. The constants and structure layouts in this header are consumed by libc, debuggers, tracers, or applications and therefore must stay stable across kernel updates.

## Important APIs/Data Structures
- Macro `#define CACHEFLUSH_D_INVAL	0x1	/* invalidate (without write back) */`.
- Macro `#define CACHEFLUSH_D_WB		0x2	/* write back (without invalidate) */`.
- Macro `#define CACHEFLUSH_D_PURGE	0x3	/* writeback and invalidate */`.
- Macro `#define CACHEFLUSH_I		0x4`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Userspace tooling depends on the exact numeric values and field layout exposed here.

## Integration Points
- Visible outside the kernel through exported UAPI headers.

## Risks
This header is ABI-sensitive. Reordering fields, changing numeric constants, or narrowing types would break userspace expectations even if the kernel still builds.

## Test/Build Signals
- Build signal is successful UAPI header export and clean compilation of consumers that include the SH asm headers.
- Runtime signal comes from syscalls, ptrace, signals, or ioctls observing the expected ABI shape.

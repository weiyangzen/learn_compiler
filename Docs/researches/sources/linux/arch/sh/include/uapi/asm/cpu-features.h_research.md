# Research: sources/linux/arch/sh/include/uapi/asm/cpu-features.h

## Purpose
Defines part of the SH userspace ABI surface. The constants and structure layouts in this header are consumed by libc, debuggers, tracers, or applications and therefore must stay stable across kernel updates.

## Important APIs/Data Structures
- Macro `#define CPU_HAS_FPU		0x0001	/* Hardware FPU support */`.
- Macro `#define CPU_HAS_P2_FLUSH_BUG	0x0002	/* Need to flush the cache in P2 area */`.
- Macro `#define CPU_HAS_MMU_PAGE_ASSOC	0x0004	/* SH3: TLB way selection bit support */`.
- Macro `#define CPU_HAS_DSP		0x0008	/* SH-DSP: DSP support */`.
- Macro `#define CPU_HAS_PERF_COUNTER	0x0010	/* Hardware performance counters */`.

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

# Research: sources/linux/arch/sh/include/uapi/asm/ioctls.h

## Purpose
Defines part of the SH userspace ABI surface. The constants and structure layouts in this header are consumed by libc, debuggers, tracers, or applications and therefore must stay stable across kernel updates.

## Important APIs/Data Structures
- Macro `#define TIOCINQ		FIONREAD`.
- Macro `#define TCGETS		0x5401`.
- Macro `#define TCSETS		0x5402`.
- Macro `#define TCSETSW		0x5403`.
- Macro `#define TCSETSF		0x5404`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <asm/ioctl.h>
- Userspace tooling depends on the exact numeric values and field layout exposed here.

## Integration Points
- Visible outside the kernel through exported UAPI headers.

## Risks
This header is ABI-sensitive. Reordering fields, changing numeric constants, or narrowing types would break userspace expectations even if the kernel still builds.

## Test/Build Signals
- Build signal is successful UAPI header export and clean compilation of consumers that include the SH asm headers.
- Runtime signal comes from syscalls, ptrace, signals, or ioctls observing the expected ABI shape.

# Research: sources/linux/arch/parisc/kernel/compat_audit.c

## Purpose
Provides the 32-bit compatibility audit class tables used by 64-bit PA-RISC kernels with compat support.

## Important APIs/Data Structures
The file is mostly declarative and exposes its contract through compile-time guards and constants rather than callable interfaces.

## Control Flow
There is no runtime branching here beyond array lookup by the audit core; the file simply instantiates the compat syscall class tables by replaying the generic audit class fragments under PA-RISC 32-bit numbering.

## Dependencies
Direct dependencies visible in the file include `linux/audit_arch.h`, `asm/unistd.h`, `asm-generic/audit_dir_write.h`, `asm-generic/audit_change_attr.h`, `asm-generic/audit_write.h`, `asm-generic/audit_read.h`, `asm-generic/audit_signal.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
It exists only because `audit.c` expects named compat class arrays when `CONFIG_COMPAT` is enabled. The arrays here are linked into the audit registration path but have no independent initialization logic.

## Risks
The code is architecture-specific and interacts with hardware or kernel core state, so the main risks are stale hardware assumptions, synchronization mistakes, and silent breakage in rarely exercised PA-RISC configurations.

## Test/Build Signals
The only clear signals are successful `CONFIG_COMPAT && CONFIG_AUDIT` builds and correct registration of the 32-bit audit classes by `audit.c`. The file has no local initcall or logging.

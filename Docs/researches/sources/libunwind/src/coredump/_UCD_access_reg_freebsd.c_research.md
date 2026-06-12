# Research: sources/libunwind/src/coredump/_UCD_access_reg_freebsd.c

## Purpose
Provides the FreeBSD coredump register accessor for architectures whose thread state is stored in FreeBSD `prstatus` notes.

## Important APIs/Data Structures
The file exports `_UCD_access_reg()`. It reads from `ui->prstatus->pr_reg` fields inside `struct UCD_info` and handles per-architecture register-number mappings for x86, x86_64, ARM, and AArch64.

## Control Flow
Writes are rejected. The function switches on `regnum` and copies the matching field out of the current thread’s `prstatus` image. ARM and AArch64 use range checks for general-purpose banks and special handling for SP/LR/PC. Unknown register numbers return `-UNW_EINVAL`.

## Dependencies
Relies on `_UCD_internal.h` for `UCD_info` and the platform-specific `UCD_proc_status_t` definition. It also depends on target register-number enums from libunwind headers pulled in transitively.

## Integration Points
Used as the `.access_reg` callback in the coredump accessor table. Its correctness is critical for cursor initialization, DWARF CFA evaluation, and proc-info lookups against the currently selected core thread.

## Risks
Architecture support is compile-time gated and incomplete outside the listed targets. Any mismatch between libunwind register numbering and FreeBSD `pr_reg` layout breaks unwinding silently or returns invalid register values.

## Test/Build Signals
Compilation on supported FreeBSD-targeted builds is the first signal. Runtime validation needs core files from each supported architecture and thread switching through `_UCD_select_thread()`.

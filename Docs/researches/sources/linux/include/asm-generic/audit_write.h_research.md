# Research: sources/linux/include/asm-generic/audit_write.h

## Purpose
Builds a generic audit syscall class for write-like operations by including directory writes and adding truncation, swap, bind, and allocation syscalls.

## Important APIs/Data Structures
Includes `asm-generic/audit_dir_write.h` and conditionally emits syscall numbers such as `swapon`, `truncate`, `truncate64`, `ftruncate`, `ftruncate64`, `bind`, and `fallocate`.

## Control Flow
Preprocessor checks include only syscalls available on the target architecture. There is no runtime logic.

## Dependencies
Requires syscall-number macros and the audit class generator context.

## Integration Points
Used by Linux audit to classify write-affecting syscalls for filters and audit watches.

## Risks
The class intentionally spans filesystem and socket operations; incorrect membership can over-audit or under-audit policy-relevant writes. Conditional guards must remain architecture-safe.

## Test/Build Signals
Cross-architecture audit builds verify macro availability. Runtime signals include audit rules firing for truncation, directory mutation, and other write-class syscalls.

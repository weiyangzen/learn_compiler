# Research: sources/linux/lib/compat_audit.c

## Purpose
`compat_audit.c` provides 32-bit/compat syscall audit class arrays and syscall classification for compat ABIs.

## Important APIs and Data Structures
- Exported/global arrays: `compat_dir_class`, `compat_read_class`, `compat_write_class`, `compat_chattr_class`, and `compat_signal_class`.
- Public helper: `audit_classify_compat_syscall(int abi, unsigned syscall)`.

## Control Flow
The class arrays are populated by including generic audit class header fragments in a context where `asm/unistd32.h` supplies compat syscall numbers. `audit_classify_compat_syscall()` switches on compat syscall numbers and returns special audit categories for open, openat, socketcall, execve, and openat2, defaulting to `AUDITSC_COMPAT`.

## Dependencies
The file depends on compat syscall numbers from `asm/unistd32.h`, audit architecture constants, generic audit class fragments, and basic init/types headers.

## Integration Points
`audit.c` delegates to this helper when `audit_is_compat()` reports a compat ABI and registers these arrays under compat audit class IDs when generic compat audit is enabled.

## Risks
- Compat syscall number availability varies by architecture and configuration.
- New compat syscalls default to `AUDITSC_COMPAT` unless explicitly classified.
- The `abi` parameter is currently unused in this helper; future ABI distinctions would require additional logic.

## Test/Build Signals
- Build on architectures with compat syscall tables and `CONFIG_AUDIT_COMPAT_GENERIC`.
- Audit tests should verify compat classification for open/openat/openat2/execve/socketcall where defined and default classification for unrelated syscall numbers.

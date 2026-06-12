# Research: sources/linux/include/linux/memfd.h

## Purpose
Declares internal helpers for Linux `memfd_create()` support, sealing validation, no-exec policy, and secret memory setup.

## Important APIs/Data Structures
- `memfd_fcntl()` handles memfd-specific fcntl commands such as seals.
- `memfd_create()` is the syscall entry prototype when enabled.
- `memfd_noexec_scope` and related constants expose the configured no-exec policy.
- `memfd_check_seals_mmap()` validates mmap permissions against file seals.
- Secret memory declarations are available under `CONFIG_SECRETMEM`.

## Control Flow
Syscall code creates an anonymous shmem-backed file with flags, fcntl paths add/query seals, and mmap paths call seal checks before allowing writable/executable mappings. Disabled configs provide syscall absence through normal build selection rather than a full alternate API here.

## Dependencies
Depends on file, fcntl, mmap, syscall, and shmem/mm definitions through include context. Secret memory support depends on `CONFIG_SECRETMEM`.

## Integration Points
Integrates syscall handling, shmem files, file sealing, executable mapping policy, and secret-memory initialization.

## Risks
Seal checks must prevent writable mappings after write seals and respect no-exec policy. Policy globals affect security behavior system-wide. Mismatches between fcntl seals and mmap validation can create write-after-seal or executable-memory holes.

## Test/Build Signals
Build signals include memfd and secretmem configs. Runtime validation should cover seal add/query, mmap denial cases, no-exec policy modes, syscall flag validation, and secretmem init when configured.

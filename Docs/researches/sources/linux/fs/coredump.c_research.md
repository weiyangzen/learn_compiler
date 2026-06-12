# Research: sources/linux/fs/coredump.c

## Purpose
This file implements Linux core-dump orchestration: selecting the dump destination from `core_pattern`, stopping peer threads, invoking the binary-format core writer, writing data safely, exposing coredump sysctls, and snapshotting VMAs for ELF-style dumpers.

## Important APIs/Data Structures
- `struct core_name` stores the expanded destination, mode, coredump mask, pipe-limit state, and whether a dump was generated.
- `struct coredump_params` carries signal info, file, limits, mm dump flags, VMA metadata, and write positions to binary-format dumpers.
- Core modes are file, pipe, Unix socket, and socket request protocol.
- Exported helpers `dump_emit()`, `dump_skip_to()`, `dump_skip()`, `dump_user_range()`, and `dump_align()` are used by core writers such as ELF.

## Control Flow
`vfs_coredump()` snapshots dumpability, prepares credentials, stops sibling threads with `coredump_wait()`, then calls `do_coredump()`. `coredump_parse()` expands `core_pattern` tokens and chooses file, pipe, or socket delivery. File mode securely opens/truncates a regular file. Pipe mode starts a usermode helper with the dump stream on stdin. Socket mode connects to an AF_UNIX receiver and optionally negotiates whether the kernel, userspace, or neither should consume the dump.

If dumping proceeds, `coredump_write()` snapshots VMAs, starts file write accounting, calls `binfmt->core_dump()`, handles deferred skip padding, and frees the VMA snapshot. Cleanup closes files, decrements pipe counts, frees the name, and releases stopped threads.

The lower half implements safe dump writes, sparse skipping, page copying for machine-check-aware systems, VMA dump-size policy, optional VMA sorting, and sysctl registration.

## Dependencies
The file depends on signal/thread control, VFS file and pipe APIs, usermode helper infrastructure, pidfs, AF_UNIX sockets when enabled, sysctl, memory-management VMA iteration, binary-format `core_dump` callbacks, and LSM/audit hooks.

## Integration Points
Signal fatal paths call `vfs_coredump()`. ELF and other binary-format dumpers call the exported dump helpers. Sysctls under `kernel` expose `core_pattern`, `core_uses_pid`, `core_pipe_limit`, `core_file_note_size_limit`, `core_sort_vma`, and `core_modes`.

## Risks
Security-sensitive path handling protects suid dumps, avoids relative paths in unsafe mode, sanitizes pattern components, validates socket paths, and checks file ownership/mode. Thread stopping, freezer interaction, and signal interruption can truncate dumps. Pipe/socket helpers can recurse or stall, so `RLIMIT_CORE == 1`, `core_pipe_limit`, and wait masks are important guardrails.

## Test/Build Signals
Validation should cover file core dumps, piped handlers, socket handlers with and without request negotiation, suid-dump safety rules, sysctl validation rollback, `core_pipe_limit`, compat/native ELF dumps, interrupted dumps, sparse output, and VMA inclusion policy for anonymous, mapped, DAX, huge, vDSO, and `VM_DONTDUMP` mappings.

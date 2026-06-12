# Research: sources/linux/arch/um/kernel/skas/uaccess.c

## Purpose
- Implements UML user-memory copy, string, clear, and futex atomic primitives by walking host-backed page tables.

## Important APIs/Data Structures
- Exported symbols/hooks: `EXPORT_SYMBOL(raw_copy_from_user);`, `EXPORT_SYMBOL(raw_copy_to_user);`, `EXPORT_SYMBOL(strncpy_from_user);`, `EXPORT_SYMBOL(__clear_user);`, ....

## Control Flow
- `buffer_op()` breaks a user copy or string operation into page-sized chunks, asks `maybe_map()` for temporary kernel mappings, and stops at the first translation or fault problem.
- The futex helpers run atomic host operations against mapped user pages after the same translation step, so faults and unsupported operations surface through Linux error returns.

## Dependencies
- Direct includes reference: `<linux/err.h>`, `<linux/highmem.h>`, `<linux/mm.h>`, `<linux/module.h>`, `<linux/sched.h>`, `<asm/current.h>`, `<asm/page.h>`, `<kern_util.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Integrates with the SKAS userspace-helper path, where kernel-side UML code mirrors state into traced host processes.

## Risks
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 368 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.

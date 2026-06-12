# Research: sources/linux/scripts/gdb/vmlinux-gdb.py

## Purpose
`vmlinux-gdb.py` is the top-level loader for Linux kernel GDB helper scripts. It sets the Python import path, checks GDB capability and debug-info suitability, then imports helper modules so their commands and functions register.

## Important APIs/Data Structures
The file does not define new commands itself. It modifies `sys.path`, probes GDB by evaluating `0` and executing an empty command, checks `linux.constants.LX_CONFIG_DEBUG_INFO_REDUCED`, and imports modules such as `linux.utils`, `linux.symbols`, `linux.modules`, `linux.tasks`, `linux.proc`, `linux.pgtable`, `linux.radixtree`, `linux.mm`, `linux.stackdepot`, `linux.page_owner`, `linux.slab`, and `linux.vmalloc`.

## Control Flow
On load, the script prepends the `scripts/gdb` directory relative to itself. If GDB is too old or the basic Python/GDB API probe fails, it prints a note. Otherwise it imports constants, rejects reduced debug information, and imports helper modules for side-effect registration.

## Dependencies
It depends on GDB's embedded Python environment and all imported Linux helper modules. It references `sys` and `gdb` directly as expected in the GDB script context.

## Integration Points
This file is the entry point used from GDB when debugging `vmlinux`. Any failure here prevents downstream `lx-*` commands from being registered.

## Risks
Reduced debug info is explicitly unsupported. Import order matters because many modules register commands at import time and depend on generated constants. Missing `sys`/`gdb` bindings outside GDB make normal Python execution fail.

## Test/Build Signals
The key smoke test is sourcing the file in GDB with a full-debug `vmlinux` and checking that representative commands such as `lx-symbols`, `lx-ps`, `lx-mounts`, and memory helpers are available.

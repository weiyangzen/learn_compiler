# Research: sources/linux/arch/um/kernel/umid.c

## Purpose
- Registers the `umid=` boot parameter and forwards identity selection into the host-side UMID manager.

## Important APIs/Data Structures
- Notable file-scope state: `static int umid_inited;`.

## Control Flow
- `set_umid_arg()` is called from the UML boot-parameter parser, suppresses duplicate assignments, and forwards the selected name to `set_umid()` while reporting collisions.

## Dependencies
- Direct includes reference: `<asm/errno.h>`, `<init.h>`, `<kern.h>`, `<os.h>`.
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 38 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.

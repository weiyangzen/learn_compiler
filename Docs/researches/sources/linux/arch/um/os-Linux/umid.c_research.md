# Research: sources/linux/arch/um/os-Linux/umid.c

## Purpose
- Creates, locks, and later removes the host-side per-instance UMID directory and pid file for UML.

## Important APIs/Data Structures
- Notable file-scope state: `static char *uml_dir = UML_DIR;`, `static int umid_setup = 0;`.
- Relevant macros or build constants: `UML_DIR`, `UMID_LEN`.

## Control Flow
- `make_umid_init()` chooses or validates an instance name, creates the `~/.uml` directory tree, locks the per-instance directory, and writes a pid file.
- Shutdown removes transient files and directories so future UML instances can reclaim the same UMID cleanly.

## Dependencies
- Direct includes reference: `<stdio.h>`, `<stdlib.h>`, `<dirent.h>`, `<errno.h>`, `<fcntl.h>`, `<signal.h>`, `<string.h>`, `<unistd.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 409 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.

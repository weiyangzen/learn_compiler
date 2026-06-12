# Research: sources/linux/io_uring/fdinfo.h

## Purpose
`fdinfo.h` declares the proc fdinfo display hook for io_uring files.

## Important APIs/Data Structures
It declares `void io_uring_show_fdinfo(struct seq_file *m, struct file *f);`.

## Control Flow
There is no control flow. Procfs integration calls the declared function when rendering fdinfo.

## Dependencies
It assumes `struct seq_file` and `struct file` declarations are visible from including code.

## Integration Points
`fdinfo.c` implements the declaration, and io_uring file operations/proc integration reference it under `CONFIG_PROC_FS`.

## Risks
Prototype mismatch would break proc integration. Disabled procfs builds must avoid referencing the function if the object is not compiled.

## Test/Build Signals
`CONFIG_PROC_FS` builds and `/proc/<pid>/fdinfo` reads validate the hook.

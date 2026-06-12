# Research: sources/linux/arch/um/kernel/exitcode.c

## Purpose
- Exposes the UML exit status through `/proc/exitcode`, allowing userspace to inspect or update the value used when the UML process terminates.

## Important APIs/Data Structures
- Primary callable surface includes `exitcode_proc_show`, `exitcode_proc_open`, `exitcode_proc_write`, `make_proc_exitcode`, `single_open`.
- Lifecycle or registration hooks appear via `__initcall(make_proc_exitcode)`.

## Control Flow
- Framework entry usually starts through `__initcall(make_proc_exitcode)`, which makes the file part of UML boot or module-registration flow.
- Early control paths tend to enter through helpers such as `exitcode_proc_open`, which prepare state or parse inputs before heavier work begins.
- Core work is performed by routines such as `exitcode_proc_write`, which carry the file's main data movement or state transitions.

## Dependencies
- It directly includes `linux/ctype.h`, `linux/init.h`, `linux/kernel.h`, `linux/module.h`, `linux/proc_fs.h`, `linux/seq_file.h`, `linux/types.h`, `linux/uaccess.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.

## Integration Points
- It participates in architecture lifecycle registration through `__initcall(make_proc_exitcode)`.

## Risks
- Host resource management is a primary risk area here: short I/O, failed ioctls, or incomplete cleanup can leak descriptors or leave guest-visible state inconsistent.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- Registration/build signals include `__initcall(make_proc_exitcode)`, which shows how the file enters UML boot or module setup.
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.

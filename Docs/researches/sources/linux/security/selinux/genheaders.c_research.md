# Research: sources/linux/security/selinux/genheaders.c

## Purpose

`genheaders.c` is a host-side build tool that generates two SELinux headers: `flask.h` and `av_permissions.h`. It converts class, permission, and initial SID mappings from included SELinux metadata into C preprocessor definitions used by the compiled SELinux kernel code.

## Important APIs/data structures

- `struct security_class_mapping` describes one security class name and its permission-name array.
- `secclass_map` is included from `"classmap.h"` and provides class names and permissions.
- `initial_sid_to_string` is included from `"initial_sid_to_string.h"` and provides initial SID names.
- `stoupperx()` duplicates a string and uppercases it for macro names.
- `usage()` prints the required command-line form: `genheaders flask.h av_permissions.h`.
- `main()` owns generation of both output files and all error handling.

## Control flow

`main()` records `argv[0]` as `progname` and requires at least two output paths. It first opens `argv[1]` for `flask.h`, writes an include guard, then iterates `secclass_map` to emit `SECCLASS_<CLASS>` numeric definitions with one-based class ids.

It then iterates `initial_sid_to_string` starting at index 1, emitting `SECINITSID_<NAME>` definitions for non-null entries and `SECINITSID_NUM` for the highest generated index. The same header also receives a generated inline helper, `security_is_socket_class(u16 kern_tclass)`, whose switch includes every class name ending in `SOCKET`.

After closing `flask.h`, the program opens `argv[2]` for `av_permissions.h`, writes its include guard, and iterates every class and permission. For each permission, it emits a `<CLASS>__<PERM>` mask using `1U << j`. It rejects any class with permission index `j >= 32` because the access vector is limited to 32 bits.

The program exits with distinct nonzero codes for usage, open, memory allocation, close, and permission-count failures.

## Dependencies

The program uses standard C library headers for I/O, allocation, strings, errno reporting, and character conversion. It depends on the SELinux metadata headers `"classmap.h"` and `"initial_sid_to_string.h"` being available on the host compiler include path.

The Makefile supplies `HOST_EXTRACFLAGS += -I$(srctree)/security/selinux/include`, which is required for included SELinux metadata. The generated code assumes kernel types such as `bool` and `u16` will be available to consumers of `flask.h`.

## Integration points

The SELinux Makefile builds this as a host program named `genheaders` and runs it to generate `flask.h` and `av_permissions.h`. Those generated headers feed the SELinux kernel objects compiled into `selinux.o`.

The generated `SECCLASS_*`, `SECINITSID_*`, and permission mask macros connect policy class metadata to C code. The generated `security_is_socket_class()` helper lets kernel SELinux code identify socket classes without hand-maintaining a separate list.

## Risks

Macro generation relies on uppercase class and permission strings being valid preprocessor identifier fragments. If metadata introduces unexpected characters, this tool does not sanitize beyond `toupper()`.

The permission limit is hard-coded to 32 bits. Adding more than 32 permissions to one class causes generation failure, which is safer than truncation but can break builds.

The socket-class helper classifies by suffix string `SOCKET`. A class whose uppercase name ends in `SOCKET` will be treated as socket-like, while a socket class with a different naming convention would be missed.

The program only checks `argc < 3`, so extra command-line arguments are ignored. This is compatible with the current Makefile but not strict argument validation.

## Test/build signals

The main build signal is successful host compilation and execution of `genheaders`, producing both `flask.h` and `av_permissions.h` during a SELinux-enabled kernel build.

Generated output should include stable include guards, one-based security class ids, expected initial SID macros, `SECINITSID_NUM`, socket-class switch cases, and permission bit masks that match the order in `classmap.h`.

Failure signals include open or close errors on generated files, out-of-memory messages from `stoupperx()` or xperm allocation paths, and the explicit "Too many permissions" error if a class exceeds 32 permissions.

# Research: sources/gcc/libgfortran/intrinsics/chmod.c

## Purpose
This file implements the `CHMOD` intrinsic, including parsing of symbolic permission strings similar to the POSIX `chmod` utility and a simpler octal mode path.

## Important APIs/Data Structures
The main worker is `chmod_internal`, wrapped by `chmod_func`, `chmod_i4_sub`, and `chmod_i8_sub`. Internal state is tracked with boolean arrays for `ugo` selectors and requested permission/copy operations, plus `stat`/`chmod`/`umask` derived `mode_t` values.

## Control Flow
If the mode string starts with a digit, the code parses it as octal and calls `chmod` directly. Otherwise it `stat`s the file, records current permissions and whether the target is a directory, snapshots the process `umask`, and then parses one comma-separated clause at a time. Each clause builds a `new_mode` from requested `u/g/o/a`, operator (`=`, `-`, `+`), permission letters, optional copy semantics (`u`, `g`, `o` as sources), and target-specific rules for `X`, `s`, and sticky bits. After each clause it mutates `file_mode`, and after all clauses it issues one final `chmod`.

## Dependencies
It depends on `libgfortran.h`, `<sys/stat.h>`, and host permission macros. Many branches are target-specific, especially MinGW, VxWorks, and `HAVE_UMASK`.

## Integration Points
This file is a substantial compatibility layer between Fortran character arguments and host permission models. It lets front-end generated code offer `CHMOD` semantics without pushing symbolic-mode parsing into the compiler.

## Risks
The parser is stateful and platform-conditional, so it is easy to regress unusual clauses such as permission-copy forms or sticky-bit handling. MinGW only supports `_S_IREAD` and `_S_IWRITE`, so semantics diverge materially from POSIX. The function also returns `1` for parse or `stat` failures and raw `chmod` return values otherwise, which is a nonuniform status surface.

## Test/Build Signals
Build coverage is feature-macro heavy. Runtime tests should cover octal modes, symbolic `u/g/o/a` clauses, permission-copy cases, `X` behavior on files versus directories, umask-sensitive clauses, and Windows/POSIX divergence.

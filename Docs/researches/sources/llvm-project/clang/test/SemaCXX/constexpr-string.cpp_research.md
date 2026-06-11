# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-string.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-string.cpp`
Purpose: very broad builtin-string/memory constexpr suite, contrasting `__builtin_*` folding with non-constexpr libc declarations. It covers `strlen`/`strcmp`/`strncmp`/`memcmp`/`bcmp`, `strchr`/`memchr`, wide-char analogs, `memcpy`/`memmove`, incomplete types, endian-sensitive byte comparisons, GNU mode, wchar-width variation, and many FIXME unsupported cases. Integration role is the main semantic contract for string/memory builtins during constant evaluation; risks are target ABI differences, null/one-past-end checks, overlap rules, and non-trivially-copyable restrictions.

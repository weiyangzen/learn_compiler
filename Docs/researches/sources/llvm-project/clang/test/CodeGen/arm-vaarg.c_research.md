# Research: sources/llvm-project/clang/test/CodeGen/arm-vaarg.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vaarg.c`
Purpose: regression test for `va_arg` on an empty struct type. `take_args` ensures Clang allocates/starts a `__va_list` but does not emit an invalid load of `%struct.Empty` when extracting `struct Empty`.

Dependencies/integration: uses the driver path with `-mfloat-abi=soft -target arm-linux-gnu`; no special headers beyond builtins. Risk/study note: the comment explains the bug class clearly: empty-aggregate vararg handling must not materialize bogus memory accesses just to “read” a zero-sized value.

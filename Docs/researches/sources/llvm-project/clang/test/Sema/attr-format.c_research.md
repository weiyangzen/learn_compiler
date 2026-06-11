# Research: sources/llvm-project/clang/test/Sema/attr-format.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-format.c`
Purpose: large general `format`/`format_arg` regression suite. Important symbols cover many accepted and rejected variants of `printf`, `printf0`, `freebsd_kprintf`, `syslog`, `gnu_printf`, `strftime`, function pointers, struct members, variadic/fixed signatures, `va_list`, and GCC diagnostic format kinds. Integration role: this is the core parser+semantic validation for format attributes, including bounds checks on argument indices and type checks on the format parameter. Risks/study notes: duplicate function names like `a2/b2/...` are intentional separate spelling families, not copy-paste errors.

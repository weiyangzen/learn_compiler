# Research: sources/llvm-project/clang/test/Driver/pch-instantiate-templates.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/pch-instantiate-templates.c`
Covers the `-fpch-instantiate-templates` toggle across clang-cl and GCC-style drivers. It shows `/Yc` in clang-cl implies the flag unless explicitly disabled, while GCC-style header compilation only enables it when asked; integration role is cross-driver parity for PCH template instantiation policy. Risk is low but behavior differences between driver modes are exactly what this file preserves.

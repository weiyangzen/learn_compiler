# Research: sources/llvm-project/clang/test/Preprocessor/init-s390x.c

Source group: `group-006025-df2e8bf0c7ca`
Grouped report: `Docs/researches/groups/group-006025-df2e8bf0c7ca_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-s390x.c`
- Purpose: regression test for s390x predefined macros on generic bare-metal-like triples and z/OS-specific triples.
- Important symbols/configuration: generic section checks 64-bit widths via `__POINTER_WIDTH__`, `__SIZEOF_LONG__`, `__INT64_TYPE__`, quad-precision `long double` constants, `__NO_INLINE__`, and architecture markers `__s390__`/`__s390x__`; z/OS section checks platform/compiler environment macros such as `__370__`, `__64BIT__`, `__MVS__`, `__XPLINK__`, `__THW_BIG_ENDIAN__`, `_LONG_LONG`, plus C++-mode `__wchar_t`.
- Dependencies: `%clang_cc1`, `FileCheck`, bare-metal vs `s390x-none-zos` triples, and language mode (`c++`, `gnu++14`).
- Integration role: protects platform identity and ABI macro contracts needed by z/Architecture headers and z/OS compatibility layers.
- Risks: the generic and z/OS environments are very different but share one file; z/OS checks mostly assert presence of vendor macros and could miss type-layout regressions outside the sampled set.
- Study notes: unlike some other 64-bit targets, the generic block does not key on `__LP64__`; it proves the data model through width/size macros instead. z/OS coverage is mostly about environment branding rather than full type tables.

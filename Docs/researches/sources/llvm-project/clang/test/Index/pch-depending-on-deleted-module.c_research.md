# Research: sources/llvm-project/clang/test/Index/pch-depending-on-deleted-module.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/pch-depending-on-deleted-module.c`
Purpose: ensure a PCH that depends on a module fails predictably after the underlying `.pcm` is deleted. The source itself is trivial; the behavior under test is serialized dependency recovery.

Important symbols/configuration: `#include "a.h"`, `%clang_cc1` with `-fmodules -fimplicit-module-maps -fdisable-module-hash`, explicit deletion of `%t/modules-cache/LibA.pcm`, then `-verify-pch` and `c-index-test -include-pch`. Dependencies are Clang modules, PCH deserialization, and `c-index-test` error propagation. Risk is environment dependence on module cache layout, partly controlled here by `-fdisable-module-hash`.

Study notes: expected outputs distinguish compiler-side failure (`module file ... not found`) from libclang-side failure (`AST deserialization error occurred`).

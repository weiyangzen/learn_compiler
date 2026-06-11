# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc32-and-aix-struct-return.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc32-and-aix-struct-return.c`
Purpose: ABI test for small-struct return conventions on 32-bit PowerPC, contrasting AIX-style sret with SVR4 integer return packing.

Important symbols/configuration: Structs `Zero` through `Nine` deliberately vary size/alignment. Runs cover FreeBSD, AIX, Linux, NetBSD, OpenBSD, plus `-maix-struct-return` and `-msvr4-struct-return`.

Dependencies: `clang_cc1`, IR signature checking via `FileCheck`.

Integration role: Ensures front-end ABI classification matches target default and explicit override flags.

Risks: Small aggregate classification is ABI-sensitive and easy to regress if target defaults change. `Four` explicitly documents that a float-containing struct returns as `i32`, not `float`, under SVR4.

Study notes: Boundary is visible at 8 bytes: `ret8` still scalar-packed, `ret9` falls back to sret even under SVR4.

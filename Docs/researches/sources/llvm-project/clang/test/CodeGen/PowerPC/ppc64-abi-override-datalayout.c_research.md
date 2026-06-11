# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-abi-override-datalayout.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-abi-override-datalayout.c`
Purpose: Minimal regression test that overriding the ABI to ELFv2 changes the LLVM datalayout string on big-endian `powerpc64-unknown-linux-gnu`.

Important symbols/configuration: Single `RUN` line with `-target-abi elfv2`; one `CHECK` on `target datalayout`.

Dependencies: Target ABI selection in Clang front end.

Integration role: Prevents silent reuse of the default ELFv1 layout when ELFv2 is requested.

Risks: Narrow check but high leverage: datalayout drift affects ABI, alignment, and IR interoperability.

Study notes: This file tests metadata/configuration output only, not any function signature.

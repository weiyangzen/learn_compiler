# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-pixel-bool-ternary.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-pixel-bool-ternary.c`
Purpose: Tests ternary-condition semantics when the condition is a vector bool or vector pixel comparison under different Altivec compatibility modes.

Important symbols/configuration: Functions `bi8`, `bi16`, `bi32`, `bi64`, `VecPixel`; `xl` mode lowers vector compare to predicate intrinsic plus scalar `select`, while `mixed`/`gcc` reject usage as a scalar condition.

Dependencies: Altivec predicate intrinsics like `llvm.ppc.altivec.vcmpequ*.p`.

Integration role: Captures nonstandard XL-compatible “vector comparison can feed ternary as scalar truth value” behavior.

Risks: Subtle front-end semantic rule. Comparison result is not a vector here; it is collapsed to a scalar predicate via PPC-specific intrinsics.

Study notes: The emitted unused `zext` is incidental; the key behavior is reduction from vector equality to scalar truth.

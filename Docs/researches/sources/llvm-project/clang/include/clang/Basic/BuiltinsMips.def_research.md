# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsMips.def

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsMips.def`
This file is the MIPS builtin database in older `.def` style. It mixes classic MIPS DSP Rev 1/2 intrinsics with a very large MSA SIMD builtin set.

Important symbols/configuration:
- Uses `BUILTIN(name, prototype, attrs)` only; unlike LSX/PPC, there is no per-entry feature string in the visible entries.
- Comments partition the file into `MIPS DSP Rev 1`, `MIPS DSP Rev 2`, and `MIPS MSA`.
- Attribute strings are mostly `"n"` or `"nc"`; the meaning is not defined here, but they are part of Clang builtin metadata.

Dependencies/integration role:
- Conforms to the generic `clang/Basic/Builtins.def` database format per the file comment.
- Supplies Clang spellings and prototype encodings for MIPS-specific builtins.
- MSA coverage closely mirrors a vector ISA surface: arithmetic, saturation, compares, loads/stores, inserts/copies, FP arithmetic, conversions, shuffles, and control-like predicates (`bz`, `bnz`).

Risks:
- Since feature gating is not visible per builtin in this file, exposure likely depends on other target-side logic; that separation can make auditing availability harder.
- Prototype strings use many near-identical signed/unsigned vector forms; mismatches would be hard to spot.
- Some comments note implementation compromises, e.g. `ffql/ffqr` “use integers since long _Fract is not implemented,” which is an ABI/user-model sharp edge.

Study notes:
- The DSP sections are small and scalar/packed-data oriented; the MSA section is the main SIMD corpus.
- Many MSA names parallel LSX names (`addv`, `maxi`, `sat`, `slli`, `splat`, `ld/st`), which helps pattern recognition.
- End-of-file `#undef BUILTIN` shows this file is meant for macro re-inclusion, not standalone compilation.

# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXMIPS.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXMIPS.td`
This is a very small RISC-V extension file for MIPS-style execution control instructions.

Important symbols/configuration:
- Uses `RISCVBuiltin` directly rather than defining a separate subclass.
- Feature gate is `xmipsexectl`.
- Builtins:
  - `mips_pause`
  - `mips_ehb`
  - `mips_ihb`

Dependencies/integration role:
- Included by `BuiltinsRISCV.td`.
- Demonstrates that the RISC-V builtin surface can host foreign-style vendor/compatibility extensions without changing the spelling prefix model.

Risks:
- The file comment says “MIPS-specific builtin database,” but the actual spellings are RISC-V builtins gated by an `xmipsexectl` feature; that naming overlap can confuse maintainers.
- All three are marked `[NoThrow, Const]` despite `void()` signatures; consumers must rely on convention, not rich semantics, to understand them.

Study notes:
- Minimal file; the main thing to notice is reuse of the top-level `RISCVBuiltin` class from the parent file.

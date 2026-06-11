# Research: sources/llvm-project/clang/lib/Format/Macros.h

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/Macros.h`
Purpose: declares macro-formatting support primitives and documents their intended model and limitations.

Important symbols/configuration:
- `MacroExpander`: API for configured macro definition lookup and expansion.
- `MacroCallReconstructor`: API for mapping expanded formatted lines back to spelled macro calls.
- Extensive file comments define the isolation constraint and one-level expansion model.

Dependencies:
- `FormatToken.h`, LLVM dense maps, forward declarations for unwrapped-line types.

Integration role:
- Contract between parser/formatter stages implementing macro-aware formatting without full preprocessing.
- File comments explain the full dataflow better than the implementation files alone.

Risks:
- The documented simplifications are semantic mismatches by design; users must provide suitable macro configs.
- Reconstruction assumes expanded and spelled streams can be resynchronized at unwrapped-line boundaries.

Study notes:
- Start here before reading either macro implementation file.
- The comments are unusually important for understanding why the subsystem exists and what it will not do.

# Research: sources/llvm-project/llvm/lib/CodeGen/JMCInstrumenter.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/JMCInstrumenter.cpp`
- Purpose: module pass implementing Just My Code instrumentation by inserting entry calls to `__CheckForDebuggerJustMyCode` and defining fallback machinery.
- Important symbols: `getFlagName()` deterministically hashes debug-info file paths into per-source flag symbol names; `attachDebugInfo()` adds debug metadata to the generated flag global; `createDefaultCheckFunction()` builds the dummy implementation; `runImpl()` instruments each defined function with a `DISubprogram`.
- Dependencies: uses debug metadata (`DISubprogram`, `DIBuilder`, `DICompileUnit`), target triple inspection, COMDAT/linker option helpers, and module utilities like `appendToUsed`.
- Integration role: runs at module level and emits both data (`.msvcjmc` or `.data.just.my.code`) and callsites, plus platform-specific fallback linkage so binaries remain linkable without an external JMC runtime.
- Platform behavior: on MSVC it emits `llvm.linker.options` with `/alternatename` and keeps a COMDAT default function; on ELF it renames the default function to `__CheckForDebuggerJustMyCode` and marks it weak.
- Risks: instrumentation is keyed off presence of `DISubprogram`; missing or normalized-path-varying debug info changes flag symbol names. The pass asserts unsupported triples and assumes it is not run twice on MSVC.
- Study notes: the path normalization and hash-based symbol naming are central, because debugger/runtime coordination depends on stable per-file flag names rather than per-function state.

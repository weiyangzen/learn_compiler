# Research: sources/gcc/libphobos/libdruntime/config/common/threadasm.S

## Purpose
This shared assembly include provides two cross-cutting pieces needed by the architecture-specific thread/fiber assembly files: a non-executable-stack note on ELF targets and a portable `CSYM` macro for symbol naming.

## Important APIs/data structures
- Macro `CSYM(name)` optionally prefixes `__USER_LABEL_PREFIX__`.
- ELF metadata section `.note.GNU-stack` is emitted on ELF BSD/Linux targets.

## Control flow
- No runtime control flow.
- Preprocessor flow selects whether to emit `.note.GNU-stack` and whether symbol names need a compiler-provided prefix.

## Dependencies
- Depends on target preprocessor macros like `__linux__`, `__FreeBSD__`, `__ELF__`, and `__USER_LABEL_PREFIX__`.
- Included from multiple assembly source files under `config/*`.

## Integration points
- Centralizes per-target symbol decoration so assembly exports match the C/D linker view.
- Prevents the final druntime library from inheriting an executable stack requirement when these assembly objects are linked in.

## Risks
- If omitted from a new assembly file, symbol mismatches or executable-stack markings can appear only on some platforms.
- The OS list for `.note.GNU-stack` is explicit; unsupported ELF targets may need updates here.

## Test/build signals
- Build signal is indirect: assembly objects that include this file should not trigger executable-stack warnings on hardened ELF systems.
- The macro use is visible in most architecture-specific reports through exported `CSYM(...)` symbols.

# Research: sources/linux/tools/objtool/weak.c

## Purpose
Provides weak fallback implementations for optional objtool features so the binary can link when ORC or KLP support is not built.

## Important APIs/Data Structures
- `UNSUPPORTED(name)` prints a standard not-implemented error and returns `ENOSYS`.
- Weak `orc_dump()`, `orc_create()`, and `cmd_klp()` are overridden by real implementations when linked.

## Control Flow
If a command reaches a weak fallback, it immediately prints an error and returns `ENOSYS`. Normal builds with real feature objects do not use these definitions.

## Dependencies
Includes objtool top-level, architecture, and builtin headers, plus libc error constants.

## Integration Points
Allows build configurations to omit feature objects while preserving common command references in `objtool.c` and other shared code.

## Risks
Return value uses positive `ENOSYS`, while many code paths use negative errors; callers should treat nonzero as failure. If link ordering fails to override a weak symbol, a feature may appear unavailable despite source being present.

## Test/Build Signals
Feature-disabled builds should link and print `error: objtool: <feature> not implemented` when invoked. Feature-enabled builds should not hit these paths.

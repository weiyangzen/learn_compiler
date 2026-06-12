# Research: sources/libunwind/include/tdep/jmpbuf.h

## Purpose
Dispatches `jmpbuf.h` inclusion to the active architecture-specific jump-buffer layout while avoiding symlink-based multiarch packaging conflicts.

## Important APIs/Data Structures
- The file is excluded entirely under `UNW_REMOTE_ONLY`.
- A compile-time architecture switch includes one of the `tdep-<arch>/jmpbuf.h` files.
- Unsupported targets trigger `#error "Unsupported arch"`.

## Control Flow
Compile-time only:
- `UNW_REMOTE_ONLY` suppresses the entire dispatcher.
- Otherwise one architecture-specific jump-buffer header is selected.

## Dependencies
- Depends on compiler target macros and the presence of the corresponding per-arch `jmpbuf.h` file.

## Integration Points
- Provides the generic include path for any code that needs `JB_*` offsets without hard-coding architecture names.

## Risks
- Remote-only builds intentionally skip these definitions, so callers must not assume `JB_*` exists in that mode.
- Any unsupported architecture fails at preprocess time.

## Test/Build Signals
- Build signal: each supported local architecture selects the proper jump-buffer header.
- Negative signal: unsupported or unhandled architectures fail clearly.

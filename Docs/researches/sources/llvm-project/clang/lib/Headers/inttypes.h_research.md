# Research: sources/llvm-project/clang/lib/Headers/inttypes.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/inttypes.h`
Purpose: wrapper around the system `<inttypes.h>` that preserves platform behavior while fixing known old-MSVC format-macro mismatches.

- Important symbols/config: special re-entrant guard handling for AIX and passthrough to system headers on z/OS (`__MVS__`). Hard error for `_MSC_VER < 1800`. For `_MSC_VER < 1900`, it undefines and redefines the 32-bit `PRI*32` and `SCN*32` macros.
- Dependencies: `#include_next <inttypes.h>` is the primary dependency; this file only patches macro values afterward.
- Integration role: standard library compatibility veneer ensuring Clang warnings and MSVC typedef/macro combinations agree, especially because older MSVC used `int32_t` as `int` but provided `long`-style format macros.
- Risks: macro rewriting is narrow and targeted; consumers relying on old MSVC’s original macro spellings would see changed expansions. No type definitions are provided here directly.
- Study notes: this is a good example of Clang’s “wrap system header, then normalize incompatibilities” strategy rather than replacing the C library header wholesale.

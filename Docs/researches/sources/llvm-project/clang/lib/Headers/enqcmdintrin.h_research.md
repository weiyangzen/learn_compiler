# Research: sources/llvm-project/clang/lib/Headers/enqcmdintrin.h

Source group: `group-004933-ee0294a61c73`
Grouped report: `Docs/researches/groups/group-004933-ee0294a61c73_research.md`

## `sources/llvm-project/clang/lib/Headers/enqcmdintrin.h`
- Purpose: exposes Intel `ENQCMD`/`ENQCMDS` enqueue-store intrinsics.
- Important symbols/configuration: direct inclusion is forbidden unless `__IMMINTRIN_H` is already active; `_DEFAULT_FN_ATTRS` enables `target("enqcmd")`.
- Implementation pattern: `_enqcmd(void *__dst, const void *__src)` and `_enqcmds(...)` are thin wrappers over `__builtin_ia32_enqcmd` / `__builtin_ia32_enqcmds`.
- Dependencies/integration role: compiler builtin bridge only; no software emulation or validation is present here.
- Risks: header comments specify 64-byte command records and distinct user vs privileged mode usage, but the API accepts raw `void *` and does not enforce size, alignment, privilege, or CPU feature checks.
- Study notes: return convention is inverted from many APIs: `0` means enqueue succeeded, `1` means failure.

# Research: sources/llvm-project/clang/lib/Headers/arm64_neon.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/arm64_neon.h`
- Purpose: Windows/MSVC compatibility shim for `arm64_neon.h`.
- Symbols/configuration: on non-MSVC it defers to the next system header with `#include_next`; on MSVC it just includes `<arm_neon.h>` behind a local include guard.
- Dependencies/integration: integration role is packaging/compatibility rather than intrinsic definition; it normalizes include behavior across toolchains.
- Risks/study notes: there is no logic beyond include routing, so the main thing to study is when Clang chooses its shim versus the platform SDK header.

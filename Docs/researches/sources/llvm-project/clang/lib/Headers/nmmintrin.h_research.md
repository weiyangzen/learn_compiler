# Research: sources/llvm-project/clang/lib/Headers/nmmintrin.h

Source group: `group-004938-48004c567745`
Grouped report: `Docs/researches/groups/group-004938-48004c567745_research.md`

## `sources/llvm-project/clang/lib/Headers/nmmintrin.h`

- Purpose: thin target-gating shim for SSE4 intrinsics. It exists mainly to preserve GCC-compatible header layout while routing SSE4.2 users to the actual definitions in `smmintrin.h`.
- Important symbols/configuration:
  - Include guard `__NMMINTRIN_H`.
  - Hard architecture check on `__i386__` / `__x86_64__`; non-x86 targets get a preprocessor error.
  - Sole functional action is `#include <smmintrin.h>`.
- Dependencies:
  - Depends entirely on `smmintrin.h` for intrinsic declarations and any attribute/config macro setup.
  - Assumes Clang/GCC-style x86 target macros are already defined by the frontend/toolchain.
- Integration role: compatibility surface in Clang’s builtin header set. Code including `<nmmintrin.h>` gets SSE4.2 support indirectly without duplicating declarations here.
- Risks:
  - No intrinsic declarations live here, so behavior and API completeness are wholly coupled to `smmintrin.h`.
  - The header-level architecture error is strict; cross-target builds that accidentally include it fail immediately.
- Study notes:
  - This file is intentionally minimal; the interesting implementation work is elsewhere.
  - The comment explicitly documents GCC compatibility as the design reason.

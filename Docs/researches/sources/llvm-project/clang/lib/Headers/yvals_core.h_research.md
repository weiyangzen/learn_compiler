# Research: sources/llvm-project/clang/lib/Headers/yvals_core.h

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Headers/yvals_core.h`
- Purpose: compatibility shim around MSVC STL’s `yvals_core.h` when compiling in `_MSC_VER` mode under Clang.
- Important symbols/configuration: if not `_MSC_VER`, it defers to the next system header unchanged; otherwise it includes the real `yvals_core.h` and rewrites `_STL_INTRIN_HEADER` to `<intrin0.h>`.
- Dependencies: `#include_next <yvals_core.h>` and downstream MSVC STL behavior keyed on `_STL_INTRIN_HEADER`.
- Integration role: ensures the MSVC STL pulls Clang’s intrinsic header entrypoint instead of MSVC’s native one.
- Risks: depends on include order and `#include_next` correctness; macro rewriting is intentionally invasive and could break if upstream STL contract changes.
- Study notes: this is a toolchain-integration shim, not a normal library header.

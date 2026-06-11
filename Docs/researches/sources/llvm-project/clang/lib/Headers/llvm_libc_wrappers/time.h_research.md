# Research: sources/llvm-project/clang/lib/Headers/llvm_libc_wrappers/time.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/llvm_libc_wrappers/time.h`
GPU wrapper for `time.h` with the same shape as `stdlib.h`: offload-only gate, `#include_next <time.h>`, target-conditioned `__LIBC_ATTRS`, then no actual declarations. It is clearly part of a broader LLVM libc offload-header strategy, but currently functions as a compilation firewall more than a feature provider. Study note: compare which wrappers already do symbol surgery (`stdio.h`) versus which are placeholders.

# Research: sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/A.framework/Headers/A.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/A.framework/Headers/A.h`
Public header including private `<A/APriv.h>`, quoted `"APriv2.h"`, and `<Z/Z.h>`, then declaring `foo`. Role is diagnostics for public headers reaching private headers. Risk/study: inclusion policy violations are intentional.

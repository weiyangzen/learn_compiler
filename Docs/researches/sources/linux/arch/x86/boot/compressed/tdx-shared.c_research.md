# Research: sources/linux/arch/x86/boot/compressed/tdx-shared.c

## Purpose
Another inclusion wrapper, this time for shared TDX C helpers that the compressed boot code wants to reuse without copying source text.

## Important APIs/Data Structures
- The only local content is `#include "error.h"` plus `#include "../../coco/tdx/tdx-shared.c"`, so exported behavior comes from the included shared file.

## Control Flow
At compile time the shared TDX helper implementation is spliced into the compressed build, with `error.h` available first so early-boot fatal paths can bind to the compressed-kernel error reporting machinery.

## Dependencies
Depends almost completely on `coco/tdx/tdx-shared.c`, which is not part of this work item. The only visible local dependency is the compressed-kernel `error.h` hook.

## Integration Points
Acts as the build bridge that allows the compressed boot subtree to reuse generic TDX helper code while swapping in its own early-boot error path.

## Risks
This file is intentionally opaque within the requested scope; the wrapper itself does not reveal the shared helper surface or semantics. Any conclusions about behavior must therefore stay limited to the inclusion relationship.

## Test/Build Signals
Build signal is successful compilation of the included shared TDX code in the compressed environment. Runtime signal is indirect through TDX boot support functioning without duplicate implementations.

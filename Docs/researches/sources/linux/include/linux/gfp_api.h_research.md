# Research: sources/linux/include/linux/gfp_api.h

## Purpose
This header is a thin compatibility include for the GFP allocation API. In this source snapshot it simply includes `linux/gfp.h`, allowing code that expects a split GFP API header to obtain the full page-allocation interface.

## Important APIs/Data Structures
No new APIs or data structures are declared directly in this file. Its effective API surface is inherited from `linux/gfp.h`, including GFP flag interpretation helpers and page/folio allocation functions.

## Control Flow
Including this header enters the include guard and delegates immediately to `linux/gfp.h`. All control flow and inline behavior come from the included header.

## Dependencies
The only direct dependency is `linux/gfp.h`. Indirect dependencies are those pulled by `gfp.h`, including GFP type definitions, mmzone, topology, allocation tags, cleanup helpers, scheduler state, and page allocator declarations.

## Integration Points
This file supports source compatibility for code that includes `linux/gfp_api.h` instead of `linux/gfp.h`. It can be used by subsystems that conceptually want allocation APIs but not flag definitions as a separate include.

## Risks
Because it includes the full GFP header, it does not reduce dependency weight. Any change to `gfp.h` affects users of this compatibility include. If code assumes this file is a narrow API boundary, that assumption is not true in this snapshot.

## Test/Build Signals
Build signals are compile success for users including `linux/gfp_api.h` alone. There are no independent runtime signals; allocator behavior should be tested through `gfp.h` APIs.

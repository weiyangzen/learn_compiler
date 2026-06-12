# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointResolverFileLine.h

## Purpose
Declares the resolver for source file, line, and optional column breakpoints. It can include inlined call sites and optionally skip function prologues.

## Important APIs/Data Structures
`BreakpointResolverFileLine` derives from `BreakpointResolver` and stores `SourceLocationSpec m_location_spec`, `bool m_skip_prologue`, and optional removed-prefix data for source-map deduction. APIs include constructor, structured-data creation/serialization, `SearchCallback`, `GetDepth`, descriptions, `CopyForBreakpoint`, `FilterContexts`, and `DeduceSourceMapping`.

## Control Flow
The search filter visits compile-unit/line contexts; matching symbol contexts are filtered and passed to base line-match handling, which chooses concrete addresses, skips prologues if requested, and adds locations.

## Dependencies
Depends on `BreakpointResolver`, `SourceLocationSpec`, optional strings, symbol-context lists, source mapping, and module search infrastructure.

## Integration Points
Target source-breakpoint commands and APIs create this resolver. It integrates with module debug info, source-map deduction, and breakpoint serialization.

## Risks
Source remapping, inlined contexts, line-table ambiguity, and prologue skipping can all move the final stop address. Removed-prefix lifetime is represented as `StringRef`, so callers must preserve referenced storage correctly.

## Test/Build Signals
File/line breakpoint tests, inline breakpoint tests, source-map tests, column breakpoint tests, and prologue-skipping tests are the key signals.

# Research: sources/linux/tools/lib/subcmd/sigchain.h

## Purpose
Declares the signal-handler stacking API for `libsubcmd`.

## Important APIs/Data Structures
Defines `typedef void (*sigchain_fun)(int)` and declares `sigchain_pop()` plus `sigchain_push_common()`.

## Control Flow
No runtime flow in the header. Callers install a common handler set and pop individual signals when handling.

## Dependencies
No external includes.

## Integration Points
Included by `pager.c` and any tool that needs scoped signal handler replacement.

## Risks
The header exposes only common push, not single-signal push, so callers cannot balance all pushes without knowing which signals were used.

## Test/Build Signals
Header inclusion and function linkage are the primary build signals.

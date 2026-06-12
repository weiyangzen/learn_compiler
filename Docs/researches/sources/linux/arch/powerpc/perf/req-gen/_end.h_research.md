# Research: sources/linux/arch/powerpc/perf/req-gen/_end.h

## Purpose
Final cleanup header for the req-gen include protocol. It clears the top-level include-name macros introduced by `_begin.h`.

## Important APIs/Data Structures
- Undefines `REQ_GEN_PREFIX`, `REQUEST_BEGIN`, and `REQUEST_END`.

## Control Flow
- No runtime behavior.
- Intended to run after request-description processing finishes.

## Dependencies
- Must match the names introduced by `_begin.h`.

## Integration Points
- Helps keep req-gen macro state local to one inclusion chain instead of leaking into unrelated code.

## Risks
- If omitted, later includes could accidentally reuse stale request-generation path macros.
- If names diverge from `_begin.h`, cleanup becomes incomplete.

## Test/Build Signals
- Build signal is absence of later macro-collision or stray-include issues in req-gen consumers.

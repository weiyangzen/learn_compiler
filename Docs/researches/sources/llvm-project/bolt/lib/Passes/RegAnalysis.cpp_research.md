# Research: sources/llvm-project/bolt/lib/Passes/RegAnalysis.cpp

## Purpose

`RegAnalysis.cpp` implements interprocedural register-use and register-clobber analysis for BOLT. It summarizes which physical registers each function uses or kills, using a call graph when available and conservative fallback assumptions when not.

## Important APIs/Data Structures

- `RegAnalysis::RegAnalysis(BinaryContext &, std::map<uint64_t, BinaryFunction> *, BinaryFunctionCallGraph *)` computes summaries with `CallGraphWalker`.
- `RegsKilledMap` and `RegsGenMap` map `BinaryFunction *` to `BitVector` register summaries.
- `ConservativeStrategy` controls fallback: all registers, ABI-clobbered registers, or none.
- `getInstUsedRegsList()` handles normal instructions directly and calls through callee summaries or conservative fallbacks.
- `getFunctionUsedRegsList()` and `getFunctionClobberList()` aggregate instruction summaries over CFG functions.

## Control Flow

Construction chooses the conservative strategy based on `--assume-abi`. If a call graph is supplied, two visitors walk the graph to fixed point: one for clobbers and one for used registers. Each visitor recomputes the current function summary and reports whether it changed.

For non-call instructions, the pass queries `MCPlusBuilder` for used or clobbered registers. For calls, it uses target-symbol resolution and callee summaries when possible; indirect calls, external/PLT-like calls, missing call graph data, and non-simple/no-CFG functions fall back conservatively. Optional stats and debug output report functions treated as clobbering all registers.

## Dependencies

This analysis depends on `BinaryContext`, `BinaryFunction`, `BinaryFunctionCallGraph`, `CallGraphWalker`, `MCRegisterInfo`, and target register-use/clobber helpers in `MCPlusBuilder`.

## Integration Points

`RegReAssign.cpp` uses this analysis in aggressive mode to drive liveness-aware register reassignment. Other BOLT dataflow consumers can use the same instruction and function summary APIs to reason across calls.

## Risks

Summary precision depends on call-graph completeness. Indirect and external calls fall back to conservative behavior, which may suppress optimizations. `--assume-abi` can improve precision but is unsafe for binaries that violate ABI register conventions. Non-simple or non-CFG functions are treated conservatively.

## Test/Build Signals

Signals include direct calls with known `BinaryFunction` targets, indirect calls, PLT/external calls, functions without CFG, and runs with and without `--assume-abi`. Debug output under `ra` shows killed and used register sets; `printStats()` reports the number and dynamic coverage of functions treated as clobbering all registers.

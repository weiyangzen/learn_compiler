# Research: sources/linux/arch/mips/include/asm/mips-boards/sim.h

## Purpose
This header exposes simulator control codes and a small inline assembly interface for toggling simulator statistics and tracing modes on supported MIPS simulators.

## Important APIs/data structures
- Control codes: `STATS_ON`, `STATS_OFF`, `STATS_CLEAR`, `STATS_DUMP`, `TRACE_ON`, `TRACE_OFF`.
- `simcfg(code)`: emits a simulator-recognized instruction sequence using `sltiu $0,$0,<imm>`.

## Control flow
1. Call `simcfg(code)` with one of the defined control constants.
2. The macro emits a single instruction carrying the immediate value.
3. The simulator interprets that instruction as an out-of-band control request.

## Dependencies
- Requires a simulator that recognizes this instruction encoding as a control channel.
- Depends on MIPS inline assembly support.

## Integration points
- Debug, benchmarking, or test code running under the supported simulator environment.

## Risks
- On real hardware or an unsupported simulator, the instruction may be inert or have undefined usefulness.
- The API is pure convention; there is no feedback path or feature detection.

## Test/build signals
- Build signal is successful macro expansion in MIPS code.
- Runtime signal is external to Linux: the simulator should enable/disable stats or tracing as requested.

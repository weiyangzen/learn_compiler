# Research: sources/linux/tools/perf/util/capstone.h

## Purpose
Declares Capstone-backed disassembly hooks and provides no-op stubs when perf is built without Capstone support.

## Important APIs/data structures
Declares `capstone__fprintf_insn_asm`, `symbol__disassemble_capstone`, and `symbol__disassemble_capstone_powerpc` under `HAVE_LIBCAPSTONE_SUPPORT`. Forward declarations keep callers independent from full annotate, machine, symbol, and thread definitions.

## Control flow
When Capstone support is absent, inline stubs return `-1`, allowing callers to fall back to other disassemblers.

## Dependencies
Includes standard integer, stdio, stdlib, Linux compiler, and Linux types headers. The implementation adds the real Capstone dependency only when enabled.

## Integration points
Included by annotation and disassembly code that wants optional Capstone behavior without scattering build-condition checks.

## Risks
Callers must treat `-1` as unsupported or failed disassembly. The function signatures expose machine/thread/cpumode context that must be valid for symbol resolution in the implementation.

## Test/build signals
Build should be checked in both Capstone-enabled and Capstone-disabled configurations. Runtime should verify fallback behavior when stubs are compiled.

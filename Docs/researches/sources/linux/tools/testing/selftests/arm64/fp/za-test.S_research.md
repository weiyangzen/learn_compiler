# Research: sources/linux/tools/testing/selftests/arm64/fp/za-test.S

## Purpose
Standalone SME ZA context-switch test. It repeatedly fills every ZA row with deterministic patterns and verifies that signal delivery and scheduling preserve the ZA matrix.

## Important APIs/Data Structures
Uses `MAXVL`, `MAXVL_B`, shadow ZA storage, scratch buffers, and SME macros `_ldr_za`, `_str_za`, `smstart_za`/related encodings from `sme-inst.h`. Pattern bits combine generation, PID, row number, and lane index.

## Control Flow
At `_start`, the program installs signal handlers, enables SME ZA state, initializes per-row patterns, then loops storing and comparing ZA rows against shadow memory. Signal handlers intentionally modify live SME state, relying on signal return to restore the interrupted context.

## Dependencies
Depends on `assembler.h`, `asm-offsets.h`, `sme-inst.h`, raw syscalls, and SME-capable runtime.

## Integration Points
Started by `fp-stress` for each supported SME VL. It is the long-running ZA preservation workload.

## Risks
Maximum VL storage is fixed at 2048 bits, matching current architectural expectations. Unsupported SME execution traps. The test is intentionally infinite until killed.

## Test/Build Signals
Assembler build success and sustained execution without abort indicate pass under stress orchestration.

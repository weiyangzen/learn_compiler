# Research: sources/linux/tools/testing/selftests/arm64/fp/zt-test.S

## Purpose
Standalone SME2 ZT0 context-switch test. It repeatedly writes a deterministic pattern into ZT0 and verifies the value after signal and scheduling activity.

## Important APIs/Data Structures
Defines fixed `ZT_SZ`/`ZT_B`, shadow `ztref`, scratch storage, pattern generation, load/store helpers using `_ldr_zt` and `_str_zt`, and signal handling routines. Pattern bits combine generation, PID, and lane index.

## Control Flow
`_start` installs signal handlers, enables the needed SME state, fills ZT0, then loops reading back and comparing ZT0 to shadow memory. Handlers perturb live SME/ZT state and rely on signal return to restore context.

## Dependencies
Depends on `assembler.h`, `asm-offsets.h`, `sme-inst.h`, raw syscalls, and SME2-capable runtime.

## Integration Points
Launched by `fp-stress` when SME2 is present. It supplies long-running ZT preservation pressure separate from ptrace tests.

## Risks
Runs indefinitely until signaled. Any mismatch in raw ZT instruction encodings or signal-frame assumptions will abort the process. It must not be run on non-SME2 systems.

## Test/Build Signals
Successful build requires assembler acceptance of the encoded instructions. Under `fp-stress`, healthy startup plus clean termination is considered pass.

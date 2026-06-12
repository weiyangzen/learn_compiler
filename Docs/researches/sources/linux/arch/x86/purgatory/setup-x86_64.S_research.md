# Research: sources/linux/arch/x86/purgatory/setup-x86_64.S

## Purpose
This assembly file is the x86-64 purgatory start sequence. It creates a minimal execution environment, calls the C integrity check, and then transfers to the final register-restoring entry stub.

## Important APIs/Data Structures
- `purgatory_start` is the entry symbol used when the purgatory image is launched.
- Embedded GDT and local stack storage provide isolated execution context.
- It calls `purgatory()` and then jumps to `entry64`.

## Control Flow
- On entry the code loads a flat GDT, sets data segments, installs a local stack, calls the C verifier, and if that returns, jumps to `entry64`.

## Dependencies
- Depends on `purgatory()` in `purgatory.c` and `entry64` in `entry64.S`.

## Integration Points
- Start of the standalone purgatory runtime.

## Risks
- The code assumes that if `purgatory()` returns, integrity verification succeeded; any hidden failure path would continue into the new kernel.

## Test/Build Signals
- Built into the purgatory binary for x86-64.

# Research: sources/linux/arch/m68k/fpsp040/x_bsun.S

## Purpose
Implements the 68040 FPSP handler for branch/set-on-unordered (`bsun`) exceptions. Its main job is to capture the architectural state, copy the fault PC into `FPIAR` for 68881/68882 compatibility, and then transfer control to the real kernel handler.

## Important APIs/Data Structures
- Exported entry point: `fpsp_bsun`.
- External dependency: `real_bsun`.
- Uses `fpsp.h` frame slots `USER_DA`, `USER_FP0`, `USER_FPCR`, `USER_FPIAR`, and `EXC_PC`.

## Control Flow
- Creates an FPSP local frame with `link`, saves the FPU state with `fsave`, and snapshots integer and FP registers into the software frame.
- Copies `EXC_PC` into `USER_FPIAR`.
- Restores the saved user register images, restores FPU state with `frestore`, tears down the local frame, and branches to `real_bsun`.

## Dependencies
- Includes `fpsp.h`.
- Relies on `real_bsun` to perform the actual OS-visible exception handling described in the comments.

## Integration Points
- Sits on the 68040 floating-point exception path before the system’s true `bsun` handler.
- Maintains compatibility with older Motorola FPUs by rewriting `FPIAR`.

## Risks
- The handler intentionally performs minimal correction; if `real_bsun` assumes more state repair than this file provides, behavior will diverge.
- Any mismatch in the saved/restored frame layout would corrupt user state before reaching the kernel handler.

## Test/Build Signals
- No tests in the file.
- Build signal is simple linkage to `real_bsun` and `fpsp.h`.
- Validation should confirm `FPIAR` reflects the exception PC and that register state survives the handoff unchanged.

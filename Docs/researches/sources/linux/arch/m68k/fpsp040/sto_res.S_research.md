# Research: sources/linux/arch/m68k/fpsp040/sto_res.S

## Purpose
Stores transcendental-library results into the architectural destination register expected by the original instruction. It exists because many library routines return in `%fp0`/`%fp1`, while the emulated instruction may target any FP register.

## Important APIs/Data Structures
- Exported entry points: `sto_res`, `sto_cos`.
- Uses `CMDREG1B(%a6)` bitfields from `fpsp.h` to extract the destination register index.
- Uses `USER_FP0` through `USER_FP3` shadow slots for destinations among `%fp0`-`%fp3`.

## Control Flow
- `sto_cos` extracts the cosine destination field, then either uses a dynamic `fmovemx` mask for `%fp4`-`%fp7` or writes into the shadow copies for `%fp0`-`%fp3`.
- `sto_res` performs the same operation for the main result in `%fp0`.
- The `fp0123` / `c_fp0123` branches special-case low FP registers because exception handlers later restore them from the stack frame shadows.

## Dependencies
- Includes `fpsp.h`.
- Depends on the command-word encoding established earlier in FPSP decode/emulation.
- Uses only local register moves; no external subroutines are called.

## Integration Points
- Called by higher-level emulation paths such as `x_unimp.S` after a software-emulated instruction has computed its result.
- `ssin.S` references `sto_cos` when implementing `sincos`.
- Correct interaction with the exception handlers depends on updating `USER_FPn` shadows for `%fp0`-`%fp3`.

## Risks
- Incorrect command-word bit extraction would write the right value to the wrong register.
- The `%fp0`-`%fp3` shadow special case is easy to overlook and would produce restore-time corruption if removed.
- There is no validation for impossible register numbers; correctness depends on upstream decode.

## Test/Build Signals
- No tests in the file.
- Build signal is simple export/linkage of `sto_res` and `sto_cos`.
- Practical validation should emulate instructions targeting every FP register, especially `%fp0`-`%fp3` versus `%fp4`-`%fp7`.

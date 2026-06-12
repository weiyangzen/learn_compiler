# Research: sources/linux/arch/m68k/fpsp040/srem_mod.S

## Purpose
Implements the Motorola 68040 FPSP software paths for floating-point `FMOD` and IEEE `FREM` on finite, nonzero extended-precision operands. The file assumes zeros, infinities, and NaNs were filtered earlier and focuses on quotient/remainder generation plus quotient-byte reporting.

## Important APIs/Data Structures
- Exported entry points: `smod`, `srem`.
- Shared FPSP frame storage from `fpsp.h`, especially `FP_SCR*`, `L_SCR3`, `L_SCR4`, and per-frame scratch locations aliased here as `Mod_Flag`, `SignX`, `SignY`, `SignQ`, `Y`, and `R`.
- Constant `Scale`, used when denormal inputs need scaling before the modulus loop.
- External dependency `t_avoid_unsupp`, indicating integration with the generic unsupported-data avoidance path.

## Control Flow
- `smod` clears `Mod_Flag`; `srem` sets it, then both fall into `Mod_Rem`.
- The setup path strips operand signs, normalizes denormal operands when needed, and computes the exponent distance `L`.
- `Mod_Loop` performs shift/subtract style quotient accumulation: compare `R` and `Y`, subtract when `R > Y`, left-shift remainder/quotient state, and iterate until the exponent-driven loop count finishes.
- `PostLoop` / `Get_Mod` decide whether scaling must be undone and whether plain MOD is enough or REM tie-breaking must run.
- `ModOrRem`, `Tie_Case`, `Last_Sub`, and `Fix_Sign` implement IEEE remainder rules around `Y/2`, odd/even quotient handling, and sign restoration.
- `Get_Q`, `Finish`, and `Rem_is_0` package the low seven quotient bits plus signed remainder for the caller.

## Dependencies
- Includes `fpsp.h` for stack-frame layout and scratch offsets.
- Uses many integer-register operations plus 68040 FPU frame conventions rather than higher-level helpers.
- Depends on upstream callers to pre-handle unsupported classes and downstream exception/reporting logic to consume the quotient byte and result.

## Integration Points
- Part of the 68040 FPSP math library dispatched from higher-level decode tables such as `tbldo.S`.
- Writes intermediate state into the current FPSP exception frame at `%a6`, so it is tightly coupled to the rest of the package’s stack layout.
- Returns results in FPSP conventions expected by common exception/result-posting code.

## Risks
- The algorithm is branch-heavy and manually manages denormal scaling, so frame-layout or sign-bit mistakes would silently corrupt both quotient and remainder.
- REM tie handling depends on parity of the synthesized quotient; that is easy to break if loop bookkeeping changes.
- The file assumes special cases were removed earlier, so incorrect dispatch could feed it unsupported data.

## Test/Build Signals
- No file-local tests appear here.
- Build signal is indirect: this file is part of the `fpsp040` assembly package and exports stable entry points for dispatcher tables.
- The extensive top-of-file algorithm comment is the main correctness signal; practical validation would need instruction-level FPSP regression tests around denormals, exact-half ties, and large exponent gaps.

# Research: sources/linux/arch/m68k/fpsp040/bugfix.S

## Purpose
This file implements FPSP workaround code for Motorola 68040 bug 1238. It detects a specific conflict pattern among queued FPU operations after certain exceptions and rewrites saved state so the processor can continue or fail predictably.

## Important APIs/Data Structures
- `b1238_fix`: main bugfix entry point.
- Frame fields such as `CU_SAVEPC`, `CMDREG1B`, `CMDREG2B`, `CMDREG3B`, `STAG`, `DTAG`, `ETEMP`, and `ETE15`: all accessed through the FPSP exception frame via `a6`.
- Labels `op0`, `op0_xu`, `op2sgl`, `finish`, and `fix_done`: major decision branches for opclass-0 versus opclass-2 conflict handling.
- External reference `fpsp_fmt_error`: format-error handling path used elsewhere in the FPSP environment.

## Control Flow
`b1238_fix` first rejects frames that are not version `$40`, lack the saved CU PC condition, or do not match the register-conflict patterns described in the comments. It then branches by operation class. In the simpler opclass-0 case it can rewrite the saved command to an opclass-2 extended move and adjust exponent tag bits. In more complex CU/XU conflict cases it saves selected frame fields, clears the current instruction state, issues `FRESTORE`/`FSAVE`, checks whether the XU instruction itself became exceptional, rebuilds a synthetic long frame if possible, restores saved fields, rewrites command encodings, and exits. If no safe fix applies, it falls through to `fix_done`.

## Dependencies
This code is tightly bound to the FPSP frame layout and Motorola 68040 microarchitectural errata. It depends on FPU save/restore instructions and helper definitions from `fpsp.h`.

## Integration Points
It is part of the exception-handling side of the FPSP, invoked after overflow/underflow/inexact handling when the surrounding code suspects bug 1238 conditions. It operates entirely on the saved FPSP frame.

## Risks
This is effectively microcode patch logic. Wrong register-field interpretation would corrupt the exception frame and produce either wrong results or crashes. The comments also note that some additional workarounds are appropriate only for earlier silicon revisions, emphasizing hardware-version sensitivity.

## Test/Build Signals
- Built unconditionally in the FPSP set.
- There are no local tests; validation requires reproducing the affected 68040 conflict scenarios and observing corrected behavior.
- The extensive inline algorithm commentary is itself a maintenance signal: the code is not safely modifiable without matching the erratum model.

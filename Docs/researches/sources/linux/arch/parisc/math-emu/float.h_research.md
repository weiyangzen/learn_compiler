# Research: sources/linux/arch/parisc/math-emu/float.h

## Purpose
- Defines the foundational bitfield, format, status-register, exception-register, and opcode constants for the PA-RISC math emulator.
- Provides the raw single, double, quad, fixed-point, and extended-precision accessors that all other emulator headers and source files build on.

## Important APIs/Data Structures
- Field accessors such as `Ssign`, `Sexponent`, `Smantissa`, `Dsign`, `Dexponent`, `Dmantissap1`, and the corresponding `Deposit_*`/`Is_*` macros describe the raw IEEE-like layouts.
- Type definitions include `sgl_floating_point`, `dbl_floating_point`, `dbl_integer`, `dbl_unsigned`, `quad_floating_point`, and the supporting `struct dint`, `struct dblwd`, and `struct quadwd`.
- Format constants (`SGL_*`, `DBL_*`, `QUAD_*`) encode bias, exponent width, significand width, thresholds, and infinity encodings.
- Status and exception register macros define rounding mode, trap enables, sticky flags, T/C bits, exception codes, and condition-bit extraction/setters.
- Opcode constants (`FTEST`, `FCNVFF`, `FCNVXF`, `FCNVFX`, `FCMP`, `FADD`, `FSUB`, `FMPY`, `FDIV`, `FREM`, etc.) provide the dispatcher vocabulary used elsewhere.

## Control Flow
- The header itself has no functions, but it encodes control decisions throughout the emulator by exposing trap-enable tests, rounding-mode queries, flag setters, and condition-field selectors.
- Later headers such as `dbl_float.h` and `cnv_float.h` layer richer arithmetic flow on top of these raw field and status primitives.
- `Set_exceptiontype_and_instr_field` and the compare-condition macros are key integration points for runtime control flow in `decode_exc.c` and compare handlers.

## Dependencies
- Includes `fpbits.h`, `hppa.h`, and `fpu.h` (with `LOCORE` defined to avoid pulling in the full C structures).
- Assumes PA-RISC bitfield helper macros such as `Bitfield_extract`, `Bitfield_deposit`, and `Bitfield_mask` are provided by the included architecture headers.

## Integration Points
- This is the base contract shared by every file in `arch/parisc/math-emu`.
- `driver.c` and `decode_exc.c` use the status/exception register macros directly, while arithmetic and conversion files use the format and trap/flag macros indirectly through `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`.
- The opcode constants tie instruction decoding to the concrete math handlers that `fpudispatch` selects.

## Risks
- Nearly all emulator semantics depend on this header; a wrong bit position or constant here would corrupt multiple subsystems at once.
- The header mixes raw layout definitions, policy constants, and opcode values, so unrelated changes can have unexpectedly wide impact.
- It intentionally redefines common names like `NULL`, which increases the chance of surprising interactions if included outside the narrow emulator context.

## Test/Build Signals
- Build signals are successful preprocessing and compilation of the entire math-emulation directory, since almost every file includes this header directly or indirectly.
- Runtime confirmation comes from coherent status flags, correct exception decoding, and consistent bitfield interpretation across arithmetic and conversion operations.
- Regressions would appear broadly as misdecoded registers, wrong opcode dispatch, incorrect rounding modes, or broken exception signaling.

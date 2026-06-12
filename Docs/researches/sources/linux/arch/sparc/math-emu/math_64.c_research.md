# Research: sources/linux/arch/sparc/math-emu/math_64.c

## Purpose
Implements software emulation for trapped SPARC64 floating-point operations, including quad-precision arithmetic, conversions, comparisons, and conditional `fmovq` variants. It bridges hardware trap state, saved FPU registers, and the shared soft-fp execution core.

## Important APIs/Data Structures
- Entry points: `do_mathemu`, `record_exception`.
- Consumes `struct pt_regs`, `struct fpustate`, `current_thread_info()->xfsr`, `fpsaved`, and `gsr`.
- Defines opcode constants for FPOP1, FPOP2, quad arithmetic, integer conversions, and conditional move forms.
- Uses a `TYPE` bitfield encoding to describe source/destination widths, packing needs, and expected trap type.

## Control Flow
- `do_mathemu` validates privilege state, records a perf emulation event, fetches the faulting instruction, and decodes supported FPOP1/FPOP2 cases.
- Conditional `fmovq` opcodes are resolved by inspecting floating-point condition codes, integer/XCC/ICC state, or register-window values; false conditions convert the trap into a NOP by clearing CEXC and advancing `tpc/tnpc`.
- For actual emulation, the function validates FSR trap type unless the trap arrived as an illegal instruction on newer cores, maps logical FPR numbers into physical saved-register slots, zero-fills unsaved halves when required, unpacks operands, executes soft-fp operations, and writes back results or condition codes.
- `record_exception` mirrors hardware FSR semantics, updates sticky bits, and advances the program counter only for non-trapping exceptions.

## Dependencies
- Includes kernel perf/uaccess headers, SPARC FPU/cache macros, local `sfp-util_64.h`, and shared soft-fp headers.
- Depends on thread-info fields, `flushw_user`, window access helpers, and SPARC64 trap/state macros.

## Integration Points
- Integrated with SPARC64 trap handling for unfinished, unimplemented, and illegal-instruction FP paths.
- Cooperates with saved-FPU ownership tracking via `fpsaved` and `FPRS_*` flags.
- Exposes software-emulation activity through `PERF_COUNT_SW_EMULATION_FAULTS`.

## Risks
- The conditional-move decode paths touch register windows and mixed 32/64-bit state, making them harder to reason about than pure arithmetic emulation.
- Trap-type validation differs across processor generations, so regressions may be hardware-family-specific.
- Result writeback depends on lazy FPU-save bookkeeping; incorrect flag handling could corrupt only part of the emulated register file.

## Test/Build Signals
- Selected by `math-emu/Makefile` for 64-bit SPARC builds.
- High-value runtime signals include correct `tpc/tnpc` advancement, correct xFSR condition-code updates, and successful emulation of conditional `fmovq` without spurious signals.

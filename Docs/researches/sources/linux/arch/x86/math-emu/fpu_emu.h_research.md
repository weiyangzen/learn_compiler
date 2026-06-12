# Research: sources/linux/arch/x86/math-emu/fpu_emu.h

## Purpose
Serves as the core internal header for the software x87 emulator: numeric constants, tag encodings, stack/register access macros, fundamental data structures, and assembler helper prototypes all live here.

## Important APIs/Data Structures
Defines `struct address`, `struct fpu__reg`/`FPU_REG`, `overrides`, `fpu_addr_modes`, tag classes like `TAG_Valid` and `TW_NaN`, stack macros such as `st(x)`, `push()`, `STACK_OVERFLOW`, sign/exponent helpers, and prototypes for low-level assembly arithmetic routines like `FPU_u_div()`, `wm_sqrt()`, `FPU_shrx()`, `FPU_div_small()`, and `FPU_round()`.

## Control Flow
The header itself has no runtime flow, but it encodes the emulator's model of the x87 stack machine: top-of-stack arithmetic, tag-word manipulation, sign/exponent extraction, and "loaded operand" flagging all depend on these definitions.

## Dependencies
Depends on `fpu_system.h`, signal-context definitions, `asm/math_emu.h`, and `fpu_asm.h`. It conditionally includes `fpu_proto.h` unless `MAKING_PROTO` is set.

## Integration Points
This is the shared substrate for essentially every file in `math-emu`. Both C and assembly helpers rely on it to agree on layout, flags, and numeric conventions.

## Risks
Because it defines the emulator's internal algebra and stack model, a bad macro here has subsystem-wide blast radius. The aggressive casting macros also assume exact packing/alignment and would be fragile across ABI changes.

## Test/Build Signals
No local tests exist, but the header is heavily included everywhere and therefore acts as a build nexus. Successful subsystem compilation is a strong signal that these shared definitions remain coherent.

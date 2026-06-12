# Research: sources/linux/lib/raid/xor/loongarch/xor_template.c

## Purpose

Provides the macro-instantiated LoongArch SIMD XOR function bodies for 2-5 input buffers.

## Important APIs and Data Structures

- Requires `LINE_WIDTH`, `XOR_FUNC_NAME(nr)`, `LD_INOUT_LINE`, `LD_AND_XOR_LINE`, and `ST_LINE` macros.
- Emits `XOR_FUNC_NAME(2)`, `(3)`, `(4)`, and `(5)`.

## Control Flow

- Each function derives the number of 64-byte lines, then loops loading the in/out destination, XORing each source line, storing the result, and advancing all pointers.
- The assembler body is supplied by the includer, so the same C control flow serves LSX and LASX.

## Dependencies

- Included by `xor_simd.c`; not intended to compile as an independent translation unit.
- Depends on includer-provided LoongArch assembly macros.

## Integration Points

- Reduces duplication between LSX and LASX variants.
- Feeds the raw functions consumed by `xor_simd_glue.c`.

## Risks

- Missing or stale macro definitions can generate invalid code for both SIMD families.
- The template assumes full-line processing and inherits alignment/length requirements from the XOR core.

## Test and Build Signals

- Build signal is successful preprocessing and assembly through both LSX and LASX inclusions.
- Runtime signal is correctness of both registered SIMD templates under KUnit.

# Research: sources/linux/arch/powerpc/xmon/ansidecl.h

## Purpose
This imported compatibility header provides old GNU/binutils-style macros that let shared disassembler code compile under both ANSI C and traditional C conventions. In this tree it mainly supports the xmon disassembly sources.

## Important APIs/data structures
- Type and qualifier macros:
  - `PTR`, `PTRCONST`, `LONG_DOUBLE`, `CONST`, `VOLATILE`, `SIGNED`
- Prototype/function-declaration macros:
  - `EXFUN`
  - `DEFUN`
  - `DEFUN_VOID`
  - `PROTO`
  - `PARAMS`
- ANSI-mode marker:
  - `ANSI_PROTOTYPES`

## Control flow
- Preprocessor-only file.
- Chooses one macro set when `__STDC__`/platform markers indicate ANSI-capable compilation and a fallback set otherwise.

## Dependencies
- None beyond the C preprocessor.
- Included by `ppc-dis.c` to support code originally shared with GNU binutils.

## Integration points
- Helps preserve upstream-style disassembler source without rewriting legacy declaration forms.
- Its macros are only meaningful where old shared code still uses them.

## Risks
- Legacy compatibility headers can obscure function signatures for readers unfamiliar with the macros.
- Since the kernel build is ANSI C capable, the non-ANSI branch is largely dead code and may not get exercised.

## Test/build signals
- Build signal is simple compilation of sources including it.
- No direct runtime behavior.

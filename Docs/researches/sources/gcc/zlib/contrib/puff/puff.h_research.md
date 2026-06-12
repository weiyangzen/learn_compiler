# Research: sources/gcc/zlib/contrib/puff/puff.h

## Purpose
Declares the tiny standalone `puff()` inflate API and defines `NIL`, which callers use to request a scan-only pass that computes output size without writing decompressed bytes.

## Important APIs/data structures
- `NIL`: macro for a null `unsigned char *`, used by `puff.c` to detect no-output sizing mode.
- `int puff(unsigned char *dest, unsigned long *destlen, const unsigned char *source, unsigned long *sourcelen)`: single exported function for inflate-compatible decoding.

## Control flow
- The header has no executable logic, but it codifies the two-phase usage pattern used by `pufftest.c`: call once with `dest == NIL` to determine output size, then allocate and call again to materialize output.
- The parameter comments indicate in/out semantics: destination/source pointers stay fixed, while lengths describe available space/input and are updated by the implementation.

## Dependencies
- No standard library includes are required here.
- Depends on consumers using types compatible with C's `unsigned long` and `unsigned char *`.
- Its documented behavior is implemented entirely in `puff.c`.

## Integration points
- Included by both `puff.c` and `pufftest.c`.
- Serves as the public contract for any external consumer embedding this small inflater instead of full zlib inflate.

## Risks
- The interface uses `unsigned long` lengths, so practical size limits depend on platform ABI.
- The absence of named constants or an enum for return codes means callers need documentation from `puff.c` or surrounding examples to interpret failures.
- Minimalism is intentional, but it shifts burden to callers for buffer management and retry logic.

## Test/build signals
- Indirectly validated by `pufftest.c` and the `contrib/puff/Makefile` coverage harness.
- The header is intentionally small and stable, which is a signal that the main maintenance burden sits in `puff.c`, not in interface churn.

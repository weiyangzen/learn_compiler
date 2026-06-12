# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_placement_new.h

## Purpose
This header supplies a minimal placement `new` operator for sanitizer runtime source files that need in-place construction without depending on the full standard placement-new header.

## Important APIs/data structures
- `inline void *operator new(__sanitizer::usize sz, void *p) { return p; }`

## Control flow
- There is no allocation. The operator ignores `sz` and returns the caller-provided storage address unchanged.
- The header comment explicitly says it should only be included from source files, not from headers, to limit namespace pollution and operator conflicts.

## Dependencies
- `sanitizer_internal_defs.h` for `__sanitizer::usize`.

## Integration points
- Included by sanitizer source files that need placement construction while avoiding standard library dependencies during low-level runtime builds.
- Used alongside internal allocators or mmap-backed storage where the object storage already exists.

## Risks
- Defining global `operator new` in a header is inherently invasive; the "source files only" restriction matters.
- There is no matching placement delete here because the runtime only needs the canonical placement-new form.

## Test/build signals
- Very small header; successful compilation in translation units that use placement construction is the main signal.
- The restriction against including it from headers is a build-discipline requirement rather than something enforced in code.

# Research: sources/gcc/libstdc++-v3/include/tr1/wctype.h

## Purpose
This TR1 wrapper exposes wide-character classification and conversion facilities via the `<wctype.h>`-style header by forwarding to `tr1/cwctype`.

## Important APIs/data structures
- Header guard `_GLIBCXX_TR1_WCTYPE_H`.
- Includes `bits/requires_hosted.h`.
- Includes `tr1/cwctype`.

## Control flow
- No runtime behavior.
- Inclusion path is hosted check followed by the canonical TR1 wrapper.

## Dependencies
- `bits/requires_hosted.h`
- `tr1/cwctype`

## Integration points
- Preserves TR1 header-name compatibility for wide-character classification support.

## Risks
- All semantics are delegated to `tr1/cwctype`; local failure modes are limited to include/wrapper issues.

## Test/build signals
- Compilation verifies the wrapper’s presence and hosted gating.

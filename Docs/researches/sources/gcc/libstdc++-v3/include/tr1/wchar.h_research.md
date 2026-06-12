# Research: sources/gcc/libstdc++-v3/include/tr1/wchar.h

## Purpose
This TR1 wrapper exposes wide-character facilities through the `<wchar.h>`-style TR1 header by forwarding to `tr1/cwchar`.

## Important APIs/data structures
- Header guard `_GLIBCXX_TR1_WCHAR_H`.
- Includes `bits/requires_hosted.h`.
- Includes `tr1/cwchar`.

## Control flow
- No runtime or template logic.
- It enforces hosted mode, then includes the canonical TR1 wrapper.

## Dependencies
- `bits/requires_hosted.h`
- `tr1/cwchar`

## Integration points
- Supports code using TR1 C-header spellings for wide-character support in C++.

## Risks
- Entirely delegated behavior; local responsibility is just include routing and guarding.

## Test/build signals
- Build validation is limited to ensuring the wrapper remains available and correctly gated.

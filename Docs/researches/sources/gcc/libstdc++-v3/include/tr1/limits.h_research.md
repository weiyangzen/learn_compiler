# Research: sources/gcc/libstdc++-v3/include/tr1/limits.h

## Purpose
This TR1 wrapper header provides the TR1 `<limits.h>` entry point by forwarding to `tr1/climits` when hosted support is available.

## Important APIs/data structures
- Header guard `_TR1_LIMITS_H`.
- Includes `bits/requires_hosted.h` and `tr1/climits`.

## Control flow
- There is no executable logic.
- Inclusion path is a straight hosted check followed by inclusion of the canonical C++ TR1 wrapper.

## Dependencies
- `bits/requires_hosted.h`
- `tr1/climits`

## Integration points
- Supports source compatibility for code that includes the TR1 C-header spelling instead of `tr1/climits`.
- Acts as a thin alias layer within the TR1 header family.

## Risks
- Behavior is wholly delegated to the included header.
- Freestanding builds intentionally reject it through the hosted requirement.

## Test/build signals
- The file’s value is structural: correct include naming, guarding, and hosted-mode gating.
- No local APIs or tests are defined here.

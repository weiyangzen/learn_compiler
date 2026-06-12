# Research: sources/linux/drivers/gpu/drm/xe/xe_rtp_helpers.h

## Purpose
Provides private preprocessor helpers used by `xe_rtp.h` to paste macro prefixes over argument tuples.

## Important APIs/Data Structures
- `XE_RTP_PASTE_FOREACH()` dispatches to arity-specific paste macros for up to 12 tuple elements.
- `_XE_RTP_CONCAT`, `_XE_TUPLE_TAIL`, and separator macros support comma and bitwise-or expansion.
- `XE_RTP_DROP_CAST()` turns compound literal-like macro output into initializer fields.

## Control Flow
There is no runtime flow. The preprocessor recursively expands tuple elements into RTP rule/action/flag macro names.

## Dependencies
Includes `xe_args.h` for argument counting and tuple helpers. It intentionally errors if included outside `xe_rtp.h`.

## Integration Points
Only included privately by `xe_rtp.h`; all RTP table macro expansion depends on it.

## Risks
Preprocessor recursion is fixed at 12 elements. Direct inclusion is blocked. Errors in these macros can produce hard-to-debug compile failures in unrelated RTP tables.

## Test/Build Signals
Build coverage is any file defining RTP tables with multiple rules/actions. No runtime tests apply directly.

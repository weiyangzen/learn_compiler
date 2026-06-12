# Research: sources/linux/arch/arm64/boot/dts/apple/multi-die-cpp.h

## Purpose
This header provides small C-preprocessor helpers for Apple `t600x` multi-die DTS code. Its job is to let DTS authors generate node tokens and string labels from a die index or die suffix without duplicating textual boilerplate.

## Important APIs/Data Structures
The important macros are fallback definitions for `__stringify` and `__concat`, followed by the Apple-specific `DIE_NODE(a)` and `DIE_LABEL(a)` helpers. `DIE_NODE` token-pastes an argument with `DIE`, while `DIE_LABEL` stringifies that pasted token so DTS fragments can derive both symbolic node names and textual labels from one parameter.

## Control Flow
Control flow is purely preprocessor expansion. DTS includes this header, a surrounding file defines a `DIE` macro or passes a die-specific argument, and the helper macros expand into a token or string at compile time before dtc sees the final source text.

## Dependencies
It depends on the DTS CPP preprocessing path and on caller-side conventions around the `DIE` identifier. The guards around `__stringify` and `__concat` avoid conflicting with other shared macro helpers if they were already defined upstream.

## Integration Points
The header integrates with Apple's multi-die SoC descriptions, where repeating the same node skeleton for several dies would otherwise produce a lot of duplicated DTS source. It is a convenience layer that helps shared include fragments stay parameterized.

## Risks
Preprocessor helpers are concise but brittle. If a caller expects a different token-pasting order, or if `DIE` is not defined as intended in the inclusion context, the generated DTS can become syntactically valid but semantically pointed at the wrong node label.

## Test/Build Signals
The clearest signal is whether DTS preprocessing and dtc compilation succeed for Apple multi-die boards. Failures usually manifest as missing labels or malformed node names rather than runtime kernel messages.

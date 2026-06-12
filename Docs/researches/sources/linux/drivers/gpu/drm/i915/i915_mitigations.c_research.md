# Research: sources/linux/drivers/gpu/drm/i915/i915_mitigations.c

## Purpose
This file implements the `i915.mitigations` module parameter and the query used to decide whether to clear residual GPU state between contexts.

## Important APIs and Data Structures
`mitigations` is an unsigned-long bitmask defaulting to all bits set, representing `auto`. The only named mitigation in this file is `CLEAR_RESIDUALS`, exposed as `"residuals"`. The public function is `i915_mitigate_clear_residuals()`. Custom `kernel_param_ops` provide parser and formatter callbacks.

## Control Flow
`mitigations_set()` duplicates the input string, parses comma-separated tokens, handles first-token `auto` or `off`, supports `!name` and `noname` negation, validates names against `names[]`, and atomically publishes the new bitmask with `WRITE_ONCE()`. `mitigations_get()` renders `off`, `auto`, or explicit enabled/disabled names based on the stored mask. `i915_mitigate_clear_residuals()` reads the mask and tests the residuals bit.

## Dependencies
The file depends on kernel module parameter APIs, string helpers, slab allocation, `READ_ONCE`/`WRITE_ONCE`, and i915 driver naming for error messages.

## Integration Points
Context-switch or security-sensitive code can call `i915_mitigate_clear_residuals()` to decide whether to clear thread-local registers. Userspace and boot parameters configure the behavior via `i915.mitigations`.

## Risks
The default all-ones mask doubles as `auto`, so formatter logic depends on the top bit being set. Adding more mitigations must keep `names[]` smaller than the bit width. Parser tolerance for empty tokens and negation is intentional but can hide malformed repeated commas.

## Test/Build Signals
Build requires module parameter support. Runtime tests should cover `auto`, `off`, `residuals`, `noresiduals`, `!residuals`, unknown names, get-after-set formatting, and concurrent reads through `i915_mitigate_clear_residuals()`.

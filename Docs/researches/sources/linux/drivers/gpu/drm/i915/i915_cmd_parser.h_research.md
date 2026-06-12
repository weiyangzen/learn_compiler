# Research: sources/linux/drivers/gpu/drm/i915/i915_cmd_parser.h

## Purpose
`i915_cmd_parser.h` declares the public software command-parser API for i915 engines and batch buffers.

## Important APIs/Data Structures
- Declares `i915_cmd_parser_get_version()`, `intel_engine_init_cmd_parser()`, `intel_engine_cleanup_cmd_parser()`, and `intel_engine_cmd_parser()`.
- Forward-declares `drm_i915_private`, `intel_engine_cs`, and `i915_vma`.
- Defines `I915_CMD_PARSER_TRAMPOLINE_SIZE` as `8`, the extra command space needed for trampoline handling.

## Control Flow
The header establishes lifecycle flow: initialize parser fields per engine, parse/copy batches as needed, clean parser resources at engine teardown, and expose a userspace-visible parser version.

## Dependencies
- Includes `<linux/types.h>`.
- Implementation depends on engine, VMA, and GEM object details in `i915_cmd_parser.c`.

## Integration Points
- Included by engine setup and execbuffer/request submission code.
- The trampoline size constant is used by callers allocating shadow batch space.

## Risks
- The parser function requires aligned offsets/lengths and valid source/shadow VMAs; callers must satisfy implementation `GEM_BUG_ON()` assumptions.
- The trampoline size must stay synchronized with emitted trampoline commands in the implementation.

## Test/Build Signals
- Build success confirms declarations match the implementation.
- Runtime/parser behavior is validated by the tests described for `i915_cmd_parser.c`.

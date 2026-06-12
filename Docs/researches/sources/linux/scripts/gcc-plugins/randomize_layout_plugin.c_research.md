# Research: sources/linux/scripts/gcc-plugins/randomize_layout_plugin.c

## Purpose
`randomize_layout_plugin.c` implements the randstruct GCC plugin. It randomizes selected C struct field order based on a private build seed and checks for dangerous casts involving randomized struct pointer types.

## Important APIs/data structures
- Attributes: `randomize_layout`, `no_randomize_layout`, `randomize_considered`, and `randomize_performed`.
- `shuffle_seed[4]` is parsed from `randstruct_seed`.
- Jenkins PRNG state `ranctx` drives `full_shuffle()` or `performance_shuffle()`.
- `relayout_struct()` rewires `TYPE_FIELDS`, marks type attributes, handles flexible arrays, and relayouts the main variant.
- `find_bad_casts` GIMPLE pass scans assignments for suspicious pointer casts.

## Control flow
Plugin init verifies GCC version/language, parses `disable` and `performance-mode`, parses the seed, registers attributes, and if enabled registers callbacks for finish-type, finish-decl, global-variable checking, and the bad-cast pass. Completed record types are considered once; types explicitly marked or pure function-pointer ops structs are shuffled.

## Dependencies
It depends on `gcc-common.h`, generated `randomize_layout_seed.h`, GCC C frontend internals, and the GIMPLE pass generator.

## Integration points
Kbuild generates the seed header and loads the plugin for randstruct-enabled builds. Kernel annotations determine explicit randomization or opt-out; warnings from bad-cast checks guide source fixes.

## Risks
Changing struct layout is ABI-sensitive, so the plugin rejects `/uapi/` structs and preserves flexible arrays at the end. Seed exposure reveals layouts. Cast diagnostics are heuristic and include exceptions such as `IS_ERR` dominance and `container_of` temporaries.

## Test/build signals
Signals include deterministic layouts for a fixed seed, different layouts for different seeds, no randomization of opted-out/UAPI structs, and warnings for invalid casts involving randomized types.

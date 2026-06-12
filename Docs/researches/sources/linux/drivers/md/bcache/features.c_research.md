# Research: sources/linux/drivers/md/bcache/features.c

## Purpose
`features.c` implements string rendering for bcache cache-set feature bits. It mirrors the compat/ro-compat/incompat feature model and currently names supported incompatible large-bucket features.

## Important APIs/Data Structures
- `struct feature` maps a feature class (`compat`, `ro_compat`, or `incompat`), bit mask, and display string.
- `feature_list[]` contains supported named features, currently `large_bucket` for `BCH_FEATURE_INCOMPAT_LOG_LARGE_BUCKET_SIZE`.
- `compose_feature_string(type)` is a macro that appends feature names to a caller-provided buffer, surrounding enabled features with brackets.
- Public functions: `bch_print_cache_set_feature_compat()`, `bch_print_cache_set_feature_ro_compat()`, and `bch_print_cache_set_feature_incompat()`.

## Control Flow
- Each print function initializes `out = buf`, invokes `compose_feature_string()` for a feature class, and returns bytes written.
- The compose macro iterates `feature_list`, skips non-matching classes, checks the cache superblock feature bits, formats enabled features as bracketed, separates feature names with spaces, and appends a newline when at least one feature of that class is known.

## Dependencies
- Includes `bcache_ondisk.h`, `bcache.h`, and `features.h`.
- Reads `c->cache->sb.feature_compat`, `feature_ro_compat`, and `feature_incompat` through `BCH_HAS_*_FEATURE()` macros.
- Uses kernel `snprintf()` semantics for bounded buffer output.

## Integration Points
- Sysfs or diagnostic code can call the print functions to expose cache-set feature state.
- Feature definitions and support masks live in `features.h`; on-disk fields come from `bcache_ondisk.h`.

## Risks
- The compose macro advances `out` using `snprintf()` return values but does not clamp `out` after truncation, so callers must provide reasonable buffer sizes.
- `feature_list[]` must stay synchronized with supported feature masks; otherwise feature output will omit supported bits.
- Unknown feature handling is not performed here; callers must use unknown-feature helpers from `features.h` for compatibility decisions.

## Test/Build Signals
- Build coverage validates macro composition for all three feature classes.
- Runtime tests should check empty feature output, enabled incompatible feature rendering, and truncation-safe behavior with small buffers.

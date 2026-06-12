# Research: sources/linux/drivers/md/bcache/features.h

## Purpose
`features.h` defines bcache superblock feature classes, supported feature masks, generated feature accessors, unknown-feature checks, and print function prototypes.

## Important APIs/Data Structures
- Feature classes: `BCH_FEATURE_COMPAT`, `BCH_FEATURE_RO_COMPAT`, `BCH_FEATURE_INCOMPAT`, and `BCH_FEATURE_TYPE_MASK`.
- Incompatible feature masks: obsolete large-bucket support and logarithmic large-bucket-size support.
- Support masks: no compat or ro-compat features are supported; incompatible support includes both large-bucket masks.
- `BCH_HAS_COMPAT_FEATURE()`, `BCH_HAS_RO_COMPAT_FEATURE()`, and `BCH_HAS_INCOMPAT_FEATURE()` test raw superblock masks.
- Macro generators create `bch_has_feature_*()`, `bch_set_feature_*()`, and `bch_clear_feature_*()` helpers; this header instantiates helpers for `obso_large_bucket` and `large_bucket`.
- Unknown-feature helpers return whether unsupported bits are present.

## Control Flow
- Generated `bch_has_feature_*()` helpers return false for superblocks older than `BCACHE_SB_VERSION_CDEV_WITH_FEATURES`, then test the relevant feature word.
- Setter/clearer helpers directly update the relevant superblock feature bit.
- Unknown-feature helpers mask feature words against supported masks and return whether any unsupported bit remains.

## Dependencies
- Includes kernel base types and `bcache_ondisk.h` for `struct cache_sb` and superblock version constants.
- Print function prototypes depend on `struct cache_set` from bcache core headers.

## Integration Points
- Cache registration and superblock validation can reject or downgrade behavior based on unknown compat/ro-compat/incompat bits.
- Feature print functions in `features.c` expose feature state to diagnostics/sysfs.
- Large bucket handling elsewhere should use generated helpers rather than open-coded bit tests.

## Risks
- Macro concatenation uses fixed feature naming conventions; new features must match the `BCH_FEATURE_*` naming pattern exactly.
- Incorrect support masks can accept unsupported on-disk formats or reject valid cache sets.
- Generated accessors do not validate broader superblock consistency; they only manipulate bits.

## Test/Build Signals
- Compile tests should instantiate generated helpers without macro spelling errors.
- Superblock compatibility tests should cover old-version superblocks, known supported incompatible bits, and unknown bit rejection.

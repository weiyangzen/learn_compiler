# Research: sources/linux/drivers/firmware/arm_scmi/quirks.c

## Purpose
`quirks.c` implements SCMI firmware quirk registration and runtime activation. It lets narrowly scoped SCMI fixes be guarded by static keys and enabled when firmware vendor, sub-vendor, implementation version range, and optional machine compatibles match.

## Important APIs/Data Structures
`struct scmi_quirk` stores the quirk name, match tokens, parsed implementation range, static key pointer, hashtable linkage, hash key, enabled flag, and optional compatible strings.

`DEFINE_SCMI_QUIRK()` and `DEFINE_SCMI_QUIRK_EXPORTED()` create static-key-backed quirk descriptors. Exported quirks are available to loadable protocol modules.

The global quirks currently defined are `clock_rates_triplet_out_of_spec` and `perf_level_get_fc_force`. `scmi_quirks_table` is the compile-time list, and `scmi_quirks_ht` is the runtime hashtable.

## Control Flow
`scmi_quirks_initialize()` iterates the static table, parses implementation version ranges, computes a case-insensitive vendor/sub-vendor signature, and inserts each valid descriptor into the hashtable.

`scmi_quirks_enable()` is called after firmware identity is known. It probes match specificity from most specific to least specific, scans hashtable collision buckets, filters by enabled state, hash, implementation version range, and compatible list, then enables the quirk's static branch.

## Dependencies
The file uses kernel static keys, hashtables, string hashing, `kstrtouint()`, device logging, OF compatible matching, and `quirks.h` declarations.

## Integration Points
SCMI core initialization should call `scmi_quirks_initialize()` before firmware matching and `scmi_quirks_enable()` once vendor/sub-vendor/implementation data are available. SCMI protocol code wraps fixup code with `SCMI_QUIRK(name, block)` from `quirks.h`.

## Risks
Bad range strings disable the specific quirk and log an error. Hash collisions are expected, so the final full checks are critical. Compatible-less quirks can match broadly when vendor/sub-vendor/version filters are also broad. Static keys make the fast path cheap, but only after initialization order is correct.

## Test/Build Signals
The code is built only when `CONFIG_ARM_SCMI_QUIRKS` selects the implementation through the surrounding SCMI build. Useful validation is compile-time macro coverage plus boot logs showing quirk registration and `Enabling SCMI Quirk [...]` only on intended firmware identities.

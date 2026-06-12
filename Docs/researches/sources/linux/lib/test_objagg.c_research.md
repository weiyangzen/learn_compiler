# Research: sources/linux/lib/test_objagg.c

## Purpose

`test_objagg.c` validates the object aggregation (`objagg`) library. It tests root-only aggregation, delta-based aggregation, statistics reporting, and optimization hints generated from an existing aggregation state.

## Important APIs and Data Structures

- `struct tokey` is the logical object key.
- `struct world` tracks created root and delta counts, expected root payload data, object references by key, and current objects.
- `struct root` and `struct delta` are private payloads returned by objagg callbacks.
- `nodelta_ops` disables deltas so every key becomes a root.
- `delta_ops` allows deltas when a child key is within `MAX_KEY_ID_DIFF` of a parent key.
- `struct action_item` and expected-stat helpers encode a deterministic sequence of gets/puts and expected root/delta counts.
- Hints tests use `objagg_hints_get()` with `OBJAGG_OPT_ALGO_SIMPLE_GREEDY`.

## Control Flow

`test_objagg_init()` runs `test_nodelta()`, `test_delta()`, and `test_hints()` in order. The no-delta test creates one root per key, gets every key twice, verifies stats, puts every key twice, and verifies stats return to zero. The delta test walks the `action_items[]` table, applying each get or put, checking root/delta count changes, and comparing `objagg_stats_get()` output against expected stats. On failure it unwinds by applying inverse actions. The hints test builds an initial aggregation, checks stats, derives hints, creates a second aggregation with those hints, and verifies that the hinted layout matches expected hinted stats.

## Dependencies

The module depends on kernel allocation, random bytes for root payload checks, module infrastructure, and `<linux/objagg.h>`.

## Integration Points

This is a direct integration test for `objagg_create()`, `objagg_destroy()`, `objagg_obj_get()`, `objagg_obj_put()`, `objagg_stats_get()`, `objagg_stats_put()`, `objagg_hints_get()`, `objagg_hints_put()`, and `objagg_hints_stats_get()`. The callback tables exercise the library's root and delta lifecycle hooks.

## Risks

The expected stats are tightly coupled to objagg's ordering and aggregation choices; helper code allows neighboring entries with matching counts to account for limited ordering flexibility, but algorithm changes may still require updating expectations. There is a likely cleanup sensitivity in the hints path because teardown must put objects against the same aggregation that produced them. Allocation failures propagate as test failures.

## Test and Build Signals

Successful init returns `0`. Any mismatch logs a key-specific or stats-specific error and returns the negative error code. Build success requires the objagg API and hint optimization symbols.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.c

## Purpose
`bwc_complex.c` implements BWC match splitting for masks that exceed a single definer. It partitions a large match mask into simpler submasks, builds a chain of BWC submatchers, creates subrules linked through metadata register C6, deduplicates identical subrules, and supports matcher resize.

## Important APIs and Data Structures
- `mlx5hws_bwc_match_params_is_complex()` creates a temporary match template and asks definer layout calculation whether the mask needs splitting.
- `hws_bwc_matcher_split_mask()` repeatedly extracts submasks that fit in one definer, adding a C6 match for all but the first submatcher.
- `hws_submatcher_init_first()` initializes the first submatcher in the original table; `hws_submatcher_init()` initializes isolated-table submatchers.
- `hws_complex_data_actions_init()` creates shared actions: modify-header set C6 and last action.
- `hws_complex_get_subrule_data()` hashes subrule match tags, allocates chain IDs, and refcounts duplicate physical subrules.
- `hws_complex_subrule_create()` creates one subrule, using chain actions for non-final subrules and user actions for the final one.
- `mlx5hws_bwc_rule_create_complex()` builds the full subrule chain and connects `next_subrule` pointers.
- `mlx5hws_bwc_matcher_complex_move()` and `mlx5hws_bwc_matcher_complex_move_first()` move complex rules during matcher resize.

## Control Flow
Complex detection treats only `-E2BIG` from definer layout as a split requirement. Splitting copies the original mask, consumes dwords into a candidate mask until adding another dword would exceed a non-jumbo definer, and avoids ambiguous IPv6 splits where a lone low dword could be interpreted as IPv4. Up to four submasks are produced.

Matcher creation allocates all submask buffers, splits the mask, allocates complex data, creates each submatcher, then creates shared metadata and last actions. Later submatchers get isolated tables whose default miss points to the first matcher's end flow table.

Rule creation duplicates match parameters into a full `fte_match_param`, creates the first subrule, then creates later subrules after writing the previous chain ID into C6. Non-final rules set C6 to the next chain ID, jump to the next table, and end with the last action. Destroy walks the subrule chain, releases hash/refcount data, sets `skip_delete` when another logical subrule shares the physical rule, and destroys each simple subrule.

## Dependencies
The file depends on definer layout and tag creation, BWC simple matcher/rule helpers, table/action APIs, command flow-table modify, rhashtable, IDA, refcounting, metadata register C6 fields, and HWS rule resize APIs.

## Integration Points
`bwc.c` delegates complex matcher/rule lifecycle and resize here. `definer.c` determines mask fit and creates match tags used as hash keys. Command helpers connect isolated table miss behavior. Action creation supplies destination-table and modify-header actions.

## Risks
- Mask splitting modifies copies in dword chunks; it can produce extra submatchers and can reject masks beyond four submatchers.
- C6 is reserved for chaining, so user matches/actions involving C6 must coexist with complex chaining rules.
- Duplicate subrules share physical rules via hash/refcount, requiring `skip_delete` and RTC propagation during resize to be correct.
- `hws_match_params_exceeds_definer()` returns false on some non-`E2BIG` errors to let normal creation fail later, which can delay error reporting.
- Isolated table default miss must be updated before moving first-submatcher rules to avoid steering loops during resize.

## Test/Build Signals
Signals include complex masks splitting into expected submatcher counts, IPv6-address masks not being split into ambiguous low-only dwords, duplicate subrule refcount behavior, successful chained rule traffic semantics, destroy with shared subrules, resize of first submatcher updating isolated end FTs, and resize of duplicate physical subrules preserving RTCs.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.c

## Purpose
`dr_ste.c` implements common Steering Table Entry operations independent of the hardware STE format version. It handles hash calculation, STE address helpers, miss-list deletion behavior, hash-table allocation/free, formatted table initialization, match parameter extraction, builder wrapper dispatch, modify-header helper dispatch, and generic pre-checks.

## Important APIs/Data Structures
- Public STE/table APIs include `mlx5dr_ste_calc_hash_index()`, `mlx5dr_ste_set_bit_mask()`, `mlx5dr_ste_set_miss_addr()`, `mlx5dr_ste_set_hit_addr()`, `mlx5dr_ste_get_icm_addr()`, `mlx5dr_ste_get_mr_addr()`, `mlx5dr_ste_get_hw_ste()`, `mlx5dr_ste_get_miss_list()`, `mlx5dr_ste_free()`, `mlx5dr_ste_htbl_alloc()`, `mlx5dr_ste_htbl_free()`, and `mlx5dr_ste_create_next_htbl()`.
- Build APIs include `mlx5dr_ste_build_pre_check()`, `mlx5dr_ste_build_ste_arr()`, `mlx5dr_ste_copy_param()`, many `mlx5dr_ste_build_*()` wrappers, and `mlx5dr_ste_get_ctx()`.
- Action APIs include `mlx5dr_ste_set_actions_rx()`, `mlx5dr_ste_set_actions_tx()`, modify-field conversion, SET/ADD/COPY action encoding wrappers, L3 decap list validation, and modify-header chunk allocation/free.
- `struct dr_hw_ste_format` models common control/tag/mask slices of a full STE.

## Control Flow
Hashing masks the tag bytes according to the table byte mask, computes CRC32, and selects an entry by the table size. Formatting initializes a full STE through the active `mlx5dr_ste_ctx`, then makes it always-hit or always-miss depending on connection info before `dr_send.c` posts it to hardware.

Rule construction calls `mlx5dr_ste_build_ste_arr()`, which initializes each STE, applies the builder bit mask, invokes the builder's tag function, and encodes next lookup type and byte mask between adjacent builders. Match parameter copying extracts fields from firmware `fte_match_set_*` layouts into `mlx5dr_match_param`, optionally clearing consumed source bytes so callers can detect unsupported mask bits.

STE deletion handles three miss-list cases. A sole head entry is rewritten to always miss and table valid count is decremented. A head with collisions is replaced by the next collision entry, rule last-member state is updated, and the collision table is released. A middle collision updates the previous entry's miss address to bypass the removed STE. Each case queues and posts the minimal hardware update and adjusts hash-table counters.

## Dependencies
The file depends on `dr_ste.h`, CRC32, mlx5 firmware layout macros, ICM pool/table allocation, send posting helpers, matcher/rule structures, action structures, domain capabilities, and version-specific STE contexts from `dr_ste_v0.c`, `dr_ste_v1.c`, `dr_ste_v2.c`, and `dr_ste_v3.c`.

## Integration Points
`dr_matcher.c` uses pre-checks, mask copying, and builder wrapper APIs to construct matcher builder chains. `dr_rule.c` uses hash indexes, next-table creation, miss-list access, STE ref/free behavior, and STE array construction. `dr_send.c` calls `mlx5dr_ste_prepare_for_postsend()` before writing hardware memory. Action code relies on the common action wrappers and modify-header allocation routing, including pattern/argument support.

## Risks
The common code assumes each format-specific context implements the required callbacks for the selected steering format. Match parameter copying must keep offsets aligned with firmware match layouts and avoid reading beyond short buffers. Deletion paths must preserve miss-list topology, hardware miss addresses, table counters, and rule last-member pointers. The byte-mask conversion treats only `0xff` mask bytes as selected, so partial byte masks are not represented in hash distribution. Modify-header allocation switches behavior when pattern/argument support is present, making mixed capability coverage important.

## Test/Build Signals
Build signals include successful compilation of all format contexts and firmware layout macros. Runtime tests should cover hash determinism for byte masks, short and full match buffers, unsupported partial source-port and IP masks, STE chain construction for all builder wrappers used by matchers, table init as hit and miss, next-table allocation failures, all three STE free cases, modify-header allocation with and without pattern/argument support, and context selection for ConnectX-5 through ConnectX-8 formats.

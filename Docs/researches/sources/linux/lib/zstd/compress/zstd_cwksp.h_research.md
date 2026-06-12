# Research: sources/linux/lib/zstd/compress/zstd_cwksp.h

## Purpose
`zstd_cwksp.h` implements Zstd's compression workspace arena. It lets the compressor pack contexts, entropy objects, match-finder tables, aligned scratch buffers, and unaligned buffers into one caller-provided or internally allocated contiguous buffer.

## Important APIs/data structures
The central data structure is `ZSTD_cwksp`, with pointers for `workspace`, `workspaceEnd`, `objectEnd`, `tableEnd`, `tableValidEnd`, `allocStart`, and `initOnceStart`, plus allocation phase, failure flag, static/dynamic ownership, and oversize-duration tracking. Allocation phases are modeled by `ZSTD_cwksp_alloc_phase_e`: objects, aligned-init-once, aligned, and buffers. Ownership mode is modeled by `ZSTD_cwksp_static_alloc_e`.

Important helpers include size calculators (`ZSTD_cwksp_alloc_size()`, `ZSTD_cwksp_aligned64_alloc_size()`, `ZSTD_cwksp_slack_space_required()`), allocation routines (`ZSTD_cwksp_reserve_object()`, `ZSTD_cwksp_reserve_object_aligned()`, `ZSTD_cwksp_reserve_table()`, `ZSTD_cwksp_reserve_aligned_init_once()`, `ZSTD_cwksp_reserve_aligned64()`, `ZSTD_cwksp_reserve_buffer()`), lifecycle routines (`ZSTD_cwksp_init()`, `ZSTD_cwksp_create()`, `ZSTD_cwksp_free()`, `ZSTD_cwksp_move()`), and table-cleanliness helpers.

## Control flow
Allocation is phase-ordered. Objects grow upward from the start. Tables also grow upward after object allocation and are 64-byte aligned. Buffers and aligned allocations grow downward from the end. `ZSTD_cwksp_internal_advance_phase()` performs phase transitions and inserts alignment slack before tables begin. Allocation failure records `allocFailed` and returns `NULL`.

The table validity model tracks whether table memory is still known to contain bounded values. Reserving buffers can invalidate the clean range when it overlaps `tableValidEnd`. `ZSTD_cwksp_clean_tables()` zeroes only the dirty table suffix, and mark/clear helpers adjust validity without reallocating object storage. `ZSTD_cwksp_clear()` invalidates table and buffer allocations while preserving objects.

## Dependencies
The header depends on Zstd custom allocation helpers, internal memory/error definitions, portability macros, compiler helpers, and `ZSTD_isPower2()`. It is implemented almost entirely as `MEM_STATIC` functions because it is a private utility shared across compression compilation units.

## Integration points
`ZSTD_CCtx` embeds a `ZSTD_cwksp` and uses it to allocate match state tables, sequence stores, block states, temporary workspaces, dictionaries, and splitter state. Match-finder files depend on table allocation and cleanliness for safe hash/chain reuse. Entropy builders and superblock compression depend on context temporary workspaces sized through this arena.

## Risks
The phase order is strict; allocating an object after moving to table or buffer phases fails. Pointer arithmetic and alignment are central, so off-by-one or incorrect slack accounting can corrupt neighboring arena allocations. `initOnce` memory may contain previous data after its first zeroing, so consumers must not leak or rely on stale contents. Table-cleanliness guarantees are performance-critical and subtle: marking tables clean when values are not bounded can break match-finder index validity.

## Test/build signals
Signals include ASAN/MSAN/Valgrind runs, allocation-layout tests across static and dynamic workspaces, parameter-change reuse tests, workspace-too-small failure tests, table-cleaning tests, and compression tests that resize hash/chain tables across different compression parameters without reinitializing the whole context.

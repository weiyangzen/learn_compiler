# Research: sources/linux/tools/testing/radix-tree/maple.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_db714267584e_0001: lines 1-6983
- chunk_a151bac8474b_0002: lines 6984-13552
- chunk_4b70ca4bcde5_0003: lines 13553-20032
- chunk_0429ba0e3a45_0004: lines 20033-26507
- chunk_8c3711428e9b_0005: lines 26508-33630
- chunk_1d22ced94c0f_0006: lines 33631-36517

## Synthesized Findings

### chunk_db714267584e_0001 lines 1-6983

# Chunk Research: chunk_db714267584e_0001

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 1-6983

## Scope

This chunk is the opening slice of the userspace maple tree test-suite source. It sets up kernel-module compatibility macros, includes the userspace test harness and maple tree implementation shims, defines RCU test structs used later in the file, implements erase/range-walk verification helpers, and begins the large 64-bit `check_erase2_sets()` regression corpus.

The chunk does not end at a function boundary. It contains the complete `check_erase()`, `check_erase_testset()`, `mas_ce2_over_count()`, `mas_node_walk()`, `mas_descend_walk()`, `mas_tree_walk()`, `mas_range_load()`, and `check_erase2_testset()` definitions, then starts `check_erase2_sets()` and reaches only partway through `set10[]`.

## APIs And Data Defined

- Lines 11-16 define no-op module metadata macros and route `dump_stack()` to `assert(0)` for userspace testing.
- Lines 18-21 include `test.h`, `../shared/maple-shim.c`, and `../../../lib/test_maple_tree.c`, so this source directly compiles in the harness, shim, and generic maple tree tests.
- Lines 23-24 define `RCU_RANGE_COUNT` and `RCU_MT_BUG_ON(test, y)`. The latter records `test->stop = true` before delegating to `MT_BUG_ON`.
- Lines 26-59 define RCU-related state structs:
  - `struct rcu_test_struct2` tracks a tree, thread control flags, seen counters, pause state, indexed ranges, and a dump mutex.
  - `struct rcu_test_struct3` tracks one tree/range pair and stop state.
  - `struct rcu_reader_struct` stores reader role counters and a pointer to `rcu_test_struct2`.
- Lines 64-68 define `check_erase()`, a small assertion wrapper around `mtree_test_erase()`.
- Lines 70-72 define `erase_check_load`, `erase_check_insert`, and `erase_check_erase` helper macros for the local `set[]`/`entry[]` arrays in `check_erase_testset()`.
- Lines 74-326 define `check_erase_testset()`, a targeted erase, append, coalesce, RCU-root replacement, and shrinking-tree test using a 60-entry index set and two alternating entry pointers.
- Lines 331-342 define operation encoding for VM-generated crash reproductions: `STORE`, `SNULL`, `ERASE`, `ec_type_str()`, and `check_erase2_debug`.
- Lines 345-403 define `mas_ce2_over_count()`, an expected-entry-count adjustment helper for range stores/null stores that overwrite multiple existing maple tree entries.
- Lines 415-578 define a local tree-range walk stack: `mas_node_walk()`, `mas_descend_walk()`, `mas_tree_walk()`, and `mas_range_load()`. These inspect maple internals directly to find the range containing `mas->index`.
- Lines 581-722 define `check_erase2_testset()` under `CONFIG_64BIT`, executing triplets from a generated operation array and validating tree content after every operation.
- Lines 726-6983 begin `check_erase2_sets()`. Visible arrays are the short `set`, `set2`, `set3`, `set4`, large `set5` through `set9`, and the start of `set10`. The visible chunk contains 4,593 `STORE` operation lines and 1,636 `ERASE` operation lines; no `SNULL` operation lines appear before line 6983.

## Control Flow

The opening setup is straight-line macro and type definition work. `check_erase()` simply erases one index and asserts the returned pointer matches the expected value.

`check_erase_testset()` starts by registering the current thread for RCU and marking the tree RCU-aware. It inserts four sparse entries, verifies load behavior, erases middle entries under several `mt_set_non_kernel()` allocation-count settings, and checks whether root replacement differs between RCU and non-RCU mode. It then grows a leaf into a larger tree, removes selected entries to exercise coalescing, reinserts a suffix of the test set, and erases forward and backward to check tree shrinking. The final operations reinsert two entries, erase one, and unregister the RCU thread.

The range-load helpers form a manual traversal pipeline:

1. `mas_range_load()` normalizes paused/none states and calls `mas_tree_walk()`.
2. `mas_tree_walk()` starts from the tree root, handles empty/root-pointer cases, descends through nodes, retries if it sees a dead node, and marks missing entries with `MAPLE_NODE_SLOTS`.
3. `mas_descend_walk()` repeatedly decodes the current encoded node, asks `mas_node_walk()` for the offset covering the current index, follows the selected slot, and stops at a leaf.
4. `mas_node_walk()` handles dense nodes as a special case, then searches pivots in non-dense nodes to update `mas->offset` and either output leaf range bounds or narrow the internal-node min/max bounds.

`check_erase2_testset()` loops over an operation array in triplets: opcode, start, end. Before applying each operation it creates `mas_start` and `mas_end`, reads the current entries/ranges at both ends, and updates a local `entry_count` expectation. `STORE` uses `xa_mk_value(start)` as the stored value and calls `mtree_test_store_range()`. `SNULL` stores `NULL` across the range. `ERASE` erases only at `start` through `check_erase()` when an entry is present. After each operation it validates structure, checks non-empty trees have height, counts entries through `mt_for_each()`, counts again through `mas_for_each()` under `rcu_read_lock()`, rejects retry-marker loops, and asserts index 0 remains empty.

`check_erase2_sets()` has no visible execution body in this chunk beyond declarations of `entry`, `start`, and static operation arrays. The actual calls that run these arrays occur far later in the same function outside this chunk.

## State And Data Effects

- `check_erase_testset()` mutates the caller-provided `struct maple_tree` through insert, erase, and root-changing operations. It also changes test harness allocation behavior through `mt_set_non_kernel()`, toggles RCU mode through `mt_set_in_rcu()`, and relies on `rcu_register_thread()`/`rcu_unregister_thread()`.
- The local `root_node` snapshot in `check_erase_testset()` is used to assert whether erase/reinsert operations reuse or replace the root according to `mt_in_rcu(mt)`.
- `mas_node_walk()` mutates `mas->offset`; for internal nodes it also narrows `mas->min` and `mas->max`, while for leaves it writes `range_min`/`range_max`.
- `mas_tree_walk()` mutates `mas->status`, `mas->offset`, and `mas->end`, and can reset to `ma_start` on dead-node retry.
- `mas_range_load()` preserves the original requested index for retry via `mas_set(mas, index)`.
- `check_erase2_testset()` maintains `entry_count` as an expected count of non-null stored ranges, with adjustments for range splitting, overwrites, appends, null stores, and erases. It repeatedly mutates the tested maple tree and validates both structural and iterator-visible state.
- The operation arrays in `check_erase2_sets()` are static const data. They encode historically failing virtual-memory range updates with large 64-bit addresses and are only meaningful when interpreted in opcode/start/end triplets.

## Dependencies

- The file depends on `test.h` for userspace kernel-test compatibility, assertions, RCU/thread shims, and base test definitions.
- It directly includes `../shared/maple-shim.c`, which supplies userspace maple tree/kernel API shims.
- It directly includes `../../../lib/test_maple_tree.c`, which provides helpers used here such as `mtree_test_store_range()`, `mtree_test_erase()`, `check_load()`, `check_insert()`, and `MT_BUG_ON`.
- The internal traversal helpers depend on maple internals and macros/types such as `struct ma_state`, `struct maple_tree`, `struct maple_node`, `struct maple_enode`, `enum maple_type`, `ma_pivots()`, `ma_slots()`, `mas_slot()`, `mas_get_slot()`, `mte_to_node()`, `mte_node_type()`, `ma_dead_node()`, `mte_dead_node()`, `ma_is_dense()`, `ma_is_leaf()`, `mt_pivots[]`, `MAPLE_NODE_SLOTS`, `mas_start()`, `mas_root()`, `mas_data_end()`, `mas_set()`, and status predicates.
- The range regression runner depends on XArray value helpers (`xa_mk_value()`, `xa_is_zero()`), iterator APIs (`mt_for_each`, `mas_for_each`), validation/debug APIs (`mt_validate()`, `mt_height()`, `mt_dump()`, `pr_err()`), RCU read-side calls, and `ULONG_MAX`.
- The large address arrays are gated by `#if defined(CONFIG_64BIT)`, so the visible KVM/VM regression corpus is intended only for 64-bit builds.

## Risks And Invariants

- The operation arrays must remain aligned in opcode/start/end triplets. Inserting or deleting a single scalar corrupts every subsequent operation.
- `check_erase2_testset()` assumes each array size is a multiple of three. This is not asserted locally in the visible code.
- `ERASE` handling checks only `s_entry` and erases `start`; if a triplet's `end` differs, the code still models a single-index erase. That appears intentional for these reproducer arrays but is easy to misread.
- `mas_ce2_over_count()` appears to test `xa_is_zero(s_entry)` inside a loop that advances `entry`, not `xa_is_zero(entry)`. If intentional, it is modeling retry behavior at the starting entry; if accidental, it can skew overwrite counts or retry-loop behavior.
- `mas_node_walk()` and `mas_descend_walk()` intentionally read internal node pivots/slots and dead-node markers. Changes to maple node layout or RCU dead-node semantics can invalidate these helpers even if public APIs still work.
- Dense-node handling sets `mas->offset = mas->index = mas->min`, which couples the state index to the current lower bound. That is an internal invariant sensitive to dense tree semantics.
- `check_erase_testset()` asserts root replacement behavior differs under RCU. Any allocator or RCU policy change can break this test without changing lookup correctness.
- The visible `check_erase2_sets()` arrays include comments identifying historically fragile cases, including "VM Generated Crashes" and an operation sequence that "caused issues when lowering the efficiency." Those comments indicate the constants are regression artifacts, not arbitrary sample data.
- Because line 6983 falls inside `set10[]`, this chunk is not syntactically complete in isolation. A chunk-local parser will see an unterminated static array and function.

## Unresolved Cross-Chunk References

- `check_erase2_sets()` continues after line 6983. The remainder of `set10[]`, later arrays `set11[]` through `set43[]`, and the code that invokes `check_erase2_testset()` are outside this chunk.
- The closing `#endif` for the `CONFIG_64BIT` block is outside this chunk.
- Later RCU stress helpers referenced by the opening structs and `RCU_MT_BUG_ON` are outside this chunk.
- The top-level test entry points that call `check_erase_testset()` and `check_erase2_sets()` are outside this chunk.
- Full semantics of helper macros and maple internals must be resolved from included files and kernel maple tree implementation code, not from this chunk alone.


### chunk_a151bac8474b_0002 lines 6984-13552

# Chunk Research: chunk_a151bac8474b_0002

Source: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 6984-13552

## Overview

This chunk is a contiguous middle slice of the large `static const unsigned long set[]` table declared inside `check_erase2_sets()`. The table is part of the "VM Generated Crashes" regression tests and encodes replay operations for Maple Tree range store, null-store, and erase behavior. The chunk starts mid-sequence at:

```c
ERASE, 139801685483520, 139801685483520,
```

and ends mid-sequence at:

```c
STORE, 140175942696960, 140175985139711,
```

Within this line range there are 6,569 table rows, each row contributing one operation triple. The visible operation mix is approximately:

- `STORE`: 4,962 operations
- `SNULL`: 634 operations
- `ERASE`: 943 operations

The address range visible in this chunk spans from low user-space style values such as `4194304` up to `140737488351231`.

## APIs And Data Contracts

The chunk does not define callable APIs. Its effective API is the `set[]` data contract consumed by `check_erase2_testset(mt, set, ARRAY_SIZE(set))`.

Each operation is encoded as three consecutive `unsigned long` values:

- `set[i]`: operation code, one of `STORE`, `SNULL`, or `ERASE`
- `set[i + 1]`: inclusive start index
- `set[i + 2]`: inclusive end index

The opcode macros are defined earlier in the file:

- `STORE` means store a non-NULL value over the inclusive range.
- `SNULL` means store `NULL` over the inclusive range through the range-store test path.
- `ERASE` means erase/check a range or entry through the erase helper path.

For `STORE`, `check_erase2_testset()` creates a payload with `xa_mk_value(set[i + 1])`, so stored entries are deterministic and tied to the range start. For `SNULL`, the helper passes `NULL` as the stored value. For `ERASE`, the helper calls `check_erase(mt, set[i + 1], xa_mk_value(set[i + 1]))` when a start entry exists.

## Control Flow

This chunk is replayed only through the enclosing test harness:

1. `maple_tree_tests()` eventually calls `regression_tests()`.
2. `regression_tests()` calls `check_erase2_sets(&tree)`.
3. `check_erase2_sets()` initializes a Maple Tree and passes this table to `check_erase2_testset()`.
4. `check_erase2_testset()` iterates over `set[]` in steps of three.
5. For each triple, it probes the current tree at the start and end with `mas_range_load()`, updates an expected `entry_count`, performs the requested operation, then validates the tree.

Per operation validation includes:

- `mt_validate(mt)` after every operation.
- Ensuring a non-empty expected tree has height.
- Counting entries with `mt_for_each()`.
- Counting entries with `mas_for_each()` under `rcu_read_lock()`.
- Ensuring index `0` remains empty via `mtree_load(mas.tree, 0) == NULL`.

Because this chunk begins and ends inside the table, its operations rely on tree state created by preceding rows and leave state for following rows.

## State Effects

The chunk mutates only the Maple Tree under test when replayed. The table itself is `static const`.

Visible state patterns include:

- Repeated decomposition of larger stored ranges into smaller adjacent ranges.
- Single-index erases such as `ERASE, x, x` used to force boundary splitting.
- Whole-range erases and null stores that remove or clear previously stored spans.
- Dense sequences around high virtual-address-like ranges near `1407...`, heap-like ranges around `94...`, and lower process-map-like ranges such as `4194304`.
- Long tail sequences where many `STORE` operations repeatedly extend or overwrite ranges ending at `140175985139711`, likely stressing repeated left-boundary movement and parent/leaf gap accounting.

The expected entry count is not stored in the table. It is derived dynamically by `check_erase2_testset()` using current start/end entries, node offsets, range bounds, and `mas_ce2_over_count()`.

## Dependencies

This data chunk depends on declarations and helpers outside the line range:

- Opcode macros `STORE`, `SNULL`, and `ERASE`.
- `check_erase2_sets()` and the full `set[]` declaration that encloses the chunk.
- `check_erase2_testset()` as the replay engine.
- Maple Tree APIs and helpers: `mtree_test_store_range()`, `check_erase()`, `mas_range_load()`, `mas_next()`, `mt_validate()`, `mt_for_each()`, `mas_for_each()`, `mtree_load()`, `mt_height()`, and `mt_slot_count()`.
- XArray value helpers such as `xa_mk_value()` and `xa_is_zero()`.
- RCU wrappers used during iterator validation.

The chunk is compiled only under the surrounding `#if defined(CONFIG_64BIT)` section.

## Risks And Edge Cases

- Chunk boundaries are semantic hazards: line 6984 follows a `STORE` at line 6983, and line 13552 is followed by more `STORE` rows. Treating this chunk as an independent test would lose necessary prior tree state and future validation coverage.
- The operation rows rely on exact inclusive range endpoints. Off-by-one changes would materially alter node splitting, gap tracking, and entry-count expectations.
- The very large constants require `unsigned long` width; this is why the surrounding tests are gated to 64-bit builds.
- `SNULL` rows exercise NULL range stores, which are easy to confuse with erase semantics but follow different entry-count adjustment logic in the harness.
- `ERASE` rows only execute the erase check when `s_entry` exists at the start probe. Whether an erase is active depends on prior table state, not only the row itself.
- The expected count logic uses Maple Tree internals such as node offsets and loaded range bounds. If internal iterator semantics change, this replay table may expose mismatches even though the table rows are unchanged.

## Unresolved Cross-Chunk References

- The beginning of `set[]`, including its declaration and initial operations, is outside this chunk. Those rows establish the initial tree state before line 6984.
- The continuation of `set[]` after line 13552 is outside this chunk. Later rows consume the tree shape left by this chunk.
- The closing of `set[]`, the call to `check_erase2_testset(mt, set, ARRAY_SIZE(set))`, and subsequent additional regression sets are outside this chunk.
- The helper implementation details for `check_erase2_testset()`, `mas_ce2_over_count()`, and `mas_range_load()` are outside this chunk but are required to interpret the rows operationally.


### chunk_4b70ca4bcde5_0003 lines 13553-20032

# Chunk Research: chunk_4b70ca4bcde5_0003

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 13553-20032

## Scope

This chunk is a data-heavy slice of the maple tree erase/range regression tests. It starts in the middle of the local static operation table `set23[]`, contains the complete local static operation table `set24[]`, and contains the opening/middle portion of `set25[]`. These arrays live inside `check_erase2_sets(struct maple_tree *mt)`, a 64-bit erase/range test collection described nearby as tests pulled from KVM tree modifications that previously failed.

The visible operation rows are all triples of:

- `STORE, start, end`
- `SNULL, start, end`
- `ERASE, start, end`

Within this line range there are 4,987 `STORE` rows, 973 `SNULL` rows, and 516 `ERASE` rows. The rows encode replay scripts over large unsigned-long address intervals, many of them page-aligned or near page-aligned, with repeated split, overwrite, null-store, and erase patterns.

## APIs and Data Contracts

The chunk does not define callable functions, exported symbols, structs, or macros. Its API surface is the local static data consumed by the earlier helper:

- `check_erase2_testset(struct maple_tree *mt, const unsigned long *set, unsigned long size)`
- `STORE`, `SNULL`, and `ERASE` integer tags defined earlier in the file
- `ARRAY_SIZE(setN)` at call sites later in `check_erase2_sets()`

The tables depend on the invariant that each logical operation is exactly three `unsigned long` entries: operation tag, inclusive start index, inclusive end index. Any insertion, deletion, or chunk merge error that shifts one value would corrupt all following operations because the runner advances by `i += 3`.

Visible table boundaries:

- Lines 13553-13982: tail of `set23[]`; the start of `set23[]` is before this chunk.
- Lines 13983-15144: complete `set24[]`.
- Lines 15145-20032: beginning/middle of `set25[]`; the remainder of `set25[]` is after this chunk.

Later call sites in the same function run:

- `check_erase2_testset(mt, set24, ARRAY_SIZE(set24))`
- `check_erase2_testset(mt, set25, ARRAY_SIZE(set25))`

## Control Flow

There is no branch or loop syntax in this chunk itself. Runtime control flow is data-driven by the replay harness outside the chunk:

1. `check_erase2_sets()` initializes a maple tree with `MT_FLAGS_ALLOC_RANGE` and a non-kernel allocation mode via `mt_set_non_kernel(...)`.
2. `check_erase2_testset()` iterates the selected operation array in three-value increments.
3. For `STORE`, it stores `xa_mk_value(start)` over `[start, end]`.
4. For `SNULL`, it stores `NULL` over `[start, end]`, exercising null range storage and gap handling.
5. For `ERASE`, it checks and erases a value at the start index.
6. After each operation, the harness validates tree shape and cross-checks iterator counts with `mt_for_each()` and `mas_for_each()`.

The visible row patterns intentionally trigger control-flow paths in the maple tree implementation rather than in this source slice. Common patterns include:

- Store a broad range, split it with `SNULL`, then store the split fragments.
- Store adjacent or nested ranges and erase one side of the split.
- Repeatedly extend one lower bound to increasing upper bounds.
- Alternate address-space-like high ranges with low test ranges such as `4194304`, `7221248`, and `53080064`.

## State Effects

The tables mutate only the runtime state of the `struct maple_tree *mt` passed to the replay harness. They do not own storage and do not persist state outside test execution.

Expected state effects include:

- `STORE` creates or overwrites present maple tree ranges with tagged xarray values derived from the start address.
- `SNULL` creates explicit NULL-covered ranges or removes/neutralizes existing ranges depending on how the current tree spans the operation.
- `ERASE` removes previously stored entries and expects `check_erase()` to verify the value at the start address.
- The harness maintains an `entry_count` shadow model to ensure iterator-visible entries match expected tree content after every operation.

`set24[]` is fully contained and therefore can be evaluated independently by the harness once the earlier definitions are visible. `set23[]` and `set25[]` cannot be fully reasoned about from this chunk alone because this chunk lacks the start of `set23[]` and the end of `set25[]`.

## Dependencies

This chunk depends on earlier definitions and helpers in `maple.c`:

- Operation tag macros `STORE`, `SNULL`, `ERASE`.
- `erase_check_store_range`, which maps table ranges to `mtree_test_store_range()`.
- `check_erase2_testset()`, including its `entry_count` accounting and validation.
- Maple state helpers such as `MA_STATE`, `mas_range_load()`, `mas_next()`, `mas_reset()`, and `mas_for_each()`.
- Maple tree validation and inspection helpers including `mt_validate()`, `mt_height()`, `mtree_load()`, `mt_for_each()`, and `MT_BUG_ON()`.
- XArray value encoding via `xa_mk_value()`.
- RCU synchronization at call sites with `rcu_barrier()` and iterator-side `rcu_read_lock()`.

It also depends on later code in the same function for actual execution, especially the call sites for `set24` and `set25` and the tree teardown/reinitialization sequence around them.

## Risks

- The chunk boundaries split operation tables. Line 13553 starts inside `set23[]`; line 20032 ends inside `set25[]`. Any automated chunk merge must preserve exact ordering across neighboring chunks.
- The data contract is positional. A missing comma, dropped number, or inserted line can desynchronize every later triple.
- These are very large numeric ranges stored as `unsigned long`; the tests are guarded by 64-bit configuration. Porting or analyzing them under 32-bit assumptions would be invalid.
- Many ranges are adjacent by one or separated by page-sized gaps. Off-by-one changes to inclusive end indices would change split/merge behavior.
- `SNULL` rows are semantically distinct from `ERASE` rows even though both can remove visible entries. Collapsing them in analysis would miss explicit NULL-range behavior and gap validation.
- The arrays are regression inputs, not generated at runtime. Their apparent repetition is important because repeated split/overwrite sequences can expose stateful bugs in maple node layout, gap metadata, and iterator retry handling.

## Unresolved Cross-Chunk References

- The start and name context for `set23[]` are outside this chunk. This chunk only sees its trailing operations and closing brace at line 13982.
- `set25[]` continues after line 20032 and is not closed in this chunk. Its final operation count and full replay behavior require the next chunk.
- The enclosing `check_erase2_sets()` function begins before this chunk and ends after it; local variable setup, comments, and the complete sequence of set invocations are cross-chunk context.
- `set24[]` and `set25[]` call sites appear much later in the same file, outside the requested range.
- The replay semantics are defined by helper code near the top of the erase2 section, outside this chunk; this report infers runtime behavior from those visible helper definitions but the chunk itself only provides data.


### chunk_0429ba0e3a45_0004 lines 20033-26507

# Chunk Research: chunk_0429ba0e3a45_0004

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 20033-26507

## Scope

This chunk is data-heavy test input for the Maple Tree radix-tree test harness. It sits inside `check_erase2_sets()`'s large collection of static `const unsigned long` operation traces used by `check_erase2_testset()`.

The requested range starts mid-array in `set25`, includes all of `set26`, `set27`, `set28`, `set29`, `set30`, `set31`, `set32`, and `set33`, then ends mid-array in `set34`. It contains no function definitions and no direct executable statements beyond static initializer syntax. Its behavioral meaning comes from the surrounding replay interpreter at lines 581-722 and the later calls around lines 33713-33831.

## APIs And Data Defined

- The chunk contributes numeric operation triples to `static const unsigned long set25[]` through `set34[]`.
- Each triple has the form `{ opcode, start, end }`.
- `STORE` means replay a non-NULL value over `[start, end]`; the harness uses `xa_mk_value(start)` as the stored pointer-like value.
- `SNULL` means replay a NULL store over `[start, end]`; this exercises splitting, hole creation, and range removal through `mtree_test_store_range()`.
- `ERASE` means erase one index, using `check_erase(mt, start, xa_mk_value(start))`; although the triple includes an end value, the interpreter's erase path keys off `set[i + 1]`.
- Within this requested line range there are 6,455 visible operation tokens: 4,404 `STORE`, 1,250 `SNULL`, and 801 `ERASE`.
- Chunk-local per-array coverage is partial for `set25` and `set34`; complete for `set26` through `set33`.

Important visible trace themes:

- Repeated high-address VM/VMA-like ranges near user-space canonical address boundaries, for example `140737488347136-140737488351231`.
- Many split-then-store sequences where an existing range is split with `SNULL`, followed by adjacent `STORE` entries that preserve left/right subranges.
- Dense erasure sweeps in `set30`, `set31`, and later `set34`, deleting many adjacent small leaves after prior subdivision.
- Gap-regression cases named by surrounding comments: split-on-NULL followed by delete, retry during rebalancing, deleting all entries from surrounded nodes, losing data when end-node gap movement rewrites `curr`/`next`, empty-node gap movement, and `mas_prev` limit errors.

## Control Flow

The chunk's arrays are consumed by `check_erase2_testset(mt, setN, ARRAY_SIZE(setN))`.

Replay flow for each triple:

1. Build two Maple states, `mas_start` at the start address and `mas_end` at the end address.
2. Call `mas_range_load()` on both ends to discover existing entries and their covered ranges.
3. Switch on the opcode.
4. For `SNULL`, update the expected `entry_count`, then call `mtree_test_store_range(mt, start, end, NULL)`.
5. For `STORE`, compute `value = xa_mk_value(start)`, update the expected count using `mas_ce2_over_count()` when existing ranges are overwritten, then call `mtree_test_store_range(mt, start, end, value)`.
6. For `ERASE`, if the start entry exists, call `check_erase()` at the start index and decrement the expected count.
7. After every triple, call `mt_validate(mt)`, count entries with `mt_for_each()`, count again with `mas_for_each()` under RCU, and assert both counts match `entry_count`.
8. Assert `mtree_load(mas.tree, 0) == NULL`.

Outside this chunk, each array replay is wrapped by tree setup and teardown: `mt_set_non_kernel(...)`, `mas_reset(&mas)`, `mt_init_flags(mt, MT_FLAGS_ALLOC_RANGE)`, `rcu_barrier()`, `mt_validate(mt)`, and `mtree_destroy(mt)`.

## State And Data Effects

- The arrays themselves are immutable static data.
- When replayed, they mutate a `struct maple_tree` configured with `MT_FLAGS_ALLOC_RANGE`.
- Stored values are deterministic `xa_mk_value(start)` objects, so the start address doubles as both range key and test value.
- `SNULL` ranges intentionally create empty spans inside populated ranges; this stresses node splitting, coalescing, metadata updates, and gap accounting.
- `ERASE` ranges stress deletion of individual stored entries after previous range subdivision.
- The harness keeps derived state in `entry_count`, `mas_start`, `mas_end`, `s_entry`, `e_entry`, and range bounds such as `s_min/s_max` and `e_min/e_max`.
- Later validation for some visible arrays performs additional state checks: `set27` expects `mtree_load(mt, 140415537422336)` to be NULL; `set28` performs a reverse empty-area search and checks an aligned result; `set33` performs another reverse empty-area search and checks `mas.last`.

## Dependencies

- Opcode macros: `STORE`, `SNULL`, `ERASE`, and `ec_type_str()`.
- Replay helper: `check_erase2_testset()`.
- Count helper: `mas_ce2_over_count()`.
- Tree walking helpers: `mas_range_load()`, `mas_tree_walk()`, `mas_descend_walk()`, and `mas_node_walk()`.
- Maple Tree APIs and test helpers: `mtree_test_store_range()`, `check_erase()`, `mt_validate()`, `mt_for_each()`, `mas_for_each()`, `mtree_load()`, `mtree_destroy()`, `mt_init_flags()`, `mt_set_non_kernel()`, `mas_empty_area_rev()`, and `rcu_barrier()`.
- XArray encoding: `xa_mk_value()` and `xa_is_zero()`.
- Compile-time dependency: these arrays are under the 64-bit-only `check_erase2_testset()` section, guarded by `#if defined(CONFIG_64BIT)` before the interpreter.

## Risks And Invariants

- Triples must remain aligned. Inserting or deleting one number corrupts every following operation because the interpreter advances by `i += 3`.
- `STORE`, `SNULL`, and `ERASE` are numeric macro values, so replacing opcodes with raw numbers would compile but damage readability and increase review risk.
- The requested range starts and ends mid-array; chunk-local syntax is not standalone C and must not be treated as a complete initializer.
- The operation order is the test. Sorting, deduplicating, normalizing overlapping ranges, or reducing "redundant" stores would remove the historical bug trigger.
- Many ranges intentionally overlap or abut by one address. Off-by-one changes in either `start` or `end` alter whether Maple Tree code splits a node, overwrites a slot, appends an entry, or preserves a gap.
- Erase triples include an end value even though the interpreter erases by start index. Tools that assume `ERASE` is a range erase will misinterpret the test.
- Expected entry counting depends on current tree state before each operation. Any changed earlier triple may make later `entry_count` validation fail even when later lines look unrelated.
- High numeric addresses require 64-bit `unsigned long`; truncation on 32-bit builds would invalidate the traces, which is why this replay path is 64-bit gated.

## Unresolved Cross-Chunk References

- The beginning of `set25` is before line 20033, so this chunk cannot reconstruct the tree state at the first visible operation.
- The end of `set34` is after line 26507, so this chunk cannot describe the final validation state for that array.
- The interpreter and helper implementations are outside this chunk, mainly lines 331-722.
- The calls that replay these arrays and the comments explaining each historical regression are outside this chunk, mainly lines 33713-33831.
- Later arrays `set35` and beyond continue the same VM-generated crash corpus and may share assumptions with `set34`.


### chunk_8c3711428e9b_0005 lines 26508-33630

# Chunk Research: chunk_8c3711428e9b_0005

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 26508-33630

## Scope

This chunk is a middle slice of the 64-bit `check_erase2_sets()` maple tree regression corpus. It contains:

- The tail of `set34[]`, beginning mid-array at line 26508 and closing at line 26809.
- Complete local operation arrays `set35[]` through `set43[]` at lines 26810-33493.
- Local test state declarations and the beginning of the replay sequence for earlier arrays `set[]` through `set17[]` at lines 33495-33630.

The arrays are not generic data tables; they are ordered operation traces consumed by `check_erase2_testset()`. Each logical operation is encoded as a 3-word tuple:

- `STORE, start, end`: store `xa_mk_value(start)` over an inclusive range.
- `SNULL, start, end`: store `NULL` over an inclusive range.
- `ERASE, start, end`: erase at `start` and expect the erased value to match the stored `xa_mk_value(start)`.

The requested range is boundary-fragmented: it starts after `set34[]` has already begun, and it ends in the middle of the comment that introduces `set18` replay behavior.

## APIs And Test Surface

This chunk does not define externally callable APIs. Its visible program surface is static test data plus calls into maple tree test helpers.

Visible local data:

- `set34[]` tail: a large high-address trace ending in many paired `ERASE` operations. The opening declaration and early operations are before this chunk.
- `set35[]` and `set36[]`: large traces that repeatedly split, null, restore, and erase adjacent virtual-memory-like ranges. They include many 4 KiB-aligned low-end subranges, larger merged ranges, and later cleanup erases. These traces are later associated with empty-leaf-at-parent-end gap regressions outside the chunk.
- `set37[]` and `set38[]`: similar range-splitting traces with explicit post-replay load checks in the following chunk. `set37[]` is shorter and `set38[]` expands into a much larger descending/fragmenting address corpus.
- `set39[]` and `set40[]`: additional high-address traces with dense `STORE`/`SNULL`/`ERASE` patterns over adjacent and nested ranges.
- `set41[]`: a trace that first builds range-split virtual-address state, then inserts a long run of small 4 KiB-like ranges at regular offsets, and finally nulls a broad span after splitting the first of those small ranges.
- `set42[]`: a large 32-bit-address-space trace. It begins with broad `STORE` ranges, then repeatedly drills into, nulls, restores, and splits gaps. Its embedded comment records an `mmap` top-down gap-search failure involving `mas.index == 4041162752`, `mas.last == 4041191423`, and a requested size of 28672.
- `set43[]`: a short trace used for a later gap-calculation off-by-one check. It mixes a high stack-like range, a low `4194304..6443007` range, a `206158430208..206160674815` range, and a couple of high mappings.
- Local variables at lines 33495-33499: `count`, unused-in-this-chunk `ptr`, and `MA_STATE(mas, mt, 0, 0)`.

Visible helper/API calls:

- `mt_set_non_kernel(n)` changes the test harness allocation/failure mode or non-kernel behavior before selected replays.
- `mt_init_flags(mt, flags)` initializes the tree, most often with `MT_FLAGS_ALLOC_RANGE` for range-aware allocation/gap testing.
- `check_erase2_testset(mt, setN, ARRAY_SIZE(setN))` replays a tuple array and validates tree consistency after each tuple.
- `mtree_destroy(mt)` tears down each tree instance after a scenario.
- `rcu_read_lock()`, `rcu_read_unlock()`, and `rcu_barrier()` bracket or flush RCU-visible maple state after iteration/replay.
- `mas_for_each(&mas, entry, ULONG_MAX)` iterates tree entries through a maple state.
- `mas_reset(&mas)`, direct `mas.tree`/`mas.index` assignment, and `mas_empty_area_rev()` exercise reverse empty-area lookup state.
- `mtree_erase()`, `mt_find()`, `mtree_load()`, `MT_BUG_ON()`, and `BUG_ON()` provide targeted assertions around replay side effects.

## Control Flow

Most of the chunk is declarative array content. Runtime control flow begins at line 33495 inside `check_erase2_sets()`:

1. A reusable `ma_state` is declared for `mt`.
2. Earlier arrays `set[]`, `set2[]`, `set3[]`, and `set4[]` are replayed under different tree flags and `mt_set_non_kernel()` settings. These array definitions are outside the chunk.
3. `set4[]` is followed by an RCU read-side `mas_for_each()` scan that ignores `xa_is_zero(entry)`, then an RCU barrier and tree destruction.
4. `set5[]` through `set10[]` are replayed with `MT_FLAGS_ALLOC_RANGE`, with RCU barriers and fresh tree destruction between scenarios.
5. `set11[]` is replayed, then `mas_empty_area_rev(&mas, 12288, 140014592737280, 0x2000)` must produce `mas.last == 140014592573439`.
6. `set12[]` is replayed, then a full `mas_for_each()` iteration counts non-zero entries and fails if more than 13 are observed (`BUG_ON(count > 12)` before increment).
7. `set13[]` is replayed, a specific index is erased with `mtree_erase()`, and reverse empty-area search is called under RCU read lock.
8. `set14[]` and `set15[]` are replayed with standard validation/barrier/destruction sequencing.
9. `set16[]` is documented as a slot-0 limit update regression. After replay, reverse empty-area search must leave `mas.last == 139921865547775`.
10. `set17[]` is documented as a backward-walk bug involving nulls at the end. After replay, reverse empty-area search must leave `mas.last == 139953197322239`; a stricter `mas.index` assertion remains commented out.
11. The chunk ends while introducing `set18[]` replay: only the first two lines of the explanatory comment are present.

The definitions of `set35[]` through `set43[]` are visible here, but their actual replays are not in the requested range. They are therefore data dependencies for later control flow.

## State And Data Effects

The operation arrays encode precise maple tree state transitions:

- `STORE` inserts or overwrites inclusive ranges with an xarray value derived from the range start. This deliberately makes value identity track the start address used by validation.
- `SNULL` creates explicit null ranges, which are distinct from simply having no entry in many of these regression scenarios because null slots affect gap metadata and iterator behavior.
- `ERASE` removes previously stored entries and forces the helper to validate both returned values and structural accounting.

The replay block repeatedly resets tree state by destroying and reinitializing `mt`. It also mutates:

- The maple tree's allocation-range mode via `MT_FLAGS_ALLOC_RANGE`.
- Global or harness-level non-kernel behavior through `mt_set_non_kernel()`, with values such as `2`, `3`, `99`, and `100`.
- The reusable `mas` fields through `mas_reset()`, `mas.tree = mt`, `mas.index = 0`, `mas_empty_area_rev()`, and `mas_for_each()`.
- RCU-visible deferred state via `rcu_barrier()` after many replays.

The visible postconditions focus on gap metadata and iterator correctness rather than just key/value presence. Examples include exact `mas.last` values after reverse empty-area searches, absence of a found entry after `mt_find()` for a specific range, and bounded iteration counts after `set12[]`.

## Dependencies

This chunk depends on definitions and helpers outside the line range:

- The start of `check_erase2_sets()`, including `entry`, `start`, and arrays `set[]` through most of `set34[]`, is before line 26508.
- Tuple opcode macros `STORE`, `SNULL`, and `ERASE`, plus `check_erase2_testset()`, are defined earlier in the file.
- `check_erase2_testset()` depends on `mas_range_load()`, `mas_ce2_over_count()`, `erase_check_store_range()`, `check_erase()`, `mt_validate()`, `mt_for_each()`, `mas_for_each()`, `mtree_load()`, and `xa_mk_value()` to replay and verify every tuple.
- Maple tree core APIs and test harness macros come from the surrounding radix-tree/maple test environment: `struct maple_tree`, `struct ma_state`, `MA_STATE`, `MT_BUG_ON`, `BUG_ON`, `ARRAY_SIZE`, `ULONG_MAX`, `MT_FLAGS_ALLOC_RANGE`, and RCU helpers.
- The execution of `set34[]` through `set43[]` is after this chunk, so this range alone cannot show the assertions that give each late array its regression meaning.

## Risks And Edge Cases

- Boundary risk: line 26508 begins inside `set34[]`, so the report cannot reconstruct that trace's full setup from this chunk alone.
- Boundary risk: line 33630 ends before the `set18` comment and replay finish, so the reverse-walk max/parent-slot regression is only partially visible here.
- The arrays are highly order-sensitive. Reordering equivalent-looking `STORE`, `SNULL`, and `ERASE` triples would change split/merge history, gap metadata, node fullness, and retry behavior.
- Ranges are inclusive. Off-by-one mistakes at `end` values are central to these tests, especially around 4 KiB boundaries, adjacent splits, and null-at-end cases.
- Explicit null storage is semantically important. Treating `SNULL` as an erase would lose coverage for gaps that are represented through null entries or empty slots after splitting.
- The helper validates entry counts after every operation. Any manual adjustment to tuple sequences risks desynchronizing expected `entry_count` logic in `check_erase2_testset()`.
- `mt_set_non_kernel()` state must be reset to `0` after scenarios. Several visible scenarios do this explicitly; missing resets would leak harness mode into later tests.
- RCU barriers are part of the test contract. Removing or moving them may expose deferred-free or stale-node behavior differently from the intended regression coverage.
- Large decimal constants mix canonical high virtual addresses, lower process-like addresses, and 32-bit-style address ranges. They should not be normalized, truncated, or converted without preserving unsigned long semantics.

## Unresolved Cross-Chunk References

- Previous chunk: the declaration and first operations of `set34[]`, plus arrays `set[]` through `set33[]` that are replayed in the visible control-flow block.
- Previous chunk: the opening of `check_erase2_sets()` and local declarations for `entry` and `start`.
- Previous chunk: opcode macro definitions and the full `check_erase2_testset()` implementation that gives the arrays their semantics.
- Next chunk: the rest of the `set18` comment and replay, plus the rest of the replay sequence for `set19[]` through `set43[]`.
- Next chunk: the explicit postconditions for the arrays defined here, including empty-leaf gap checks for `set35[]`/`set36[]`, specific `mtree_load()` checks for `set37[]`/`set38[]`, the move-gap failure check for `set42[]`, and the gap off-by-one check for `set43[]`.
- Later file: RCU stress tests begin after the end of `check_erase2_sets()` and are separate from this erase/gap corpus.


### chunk_1d22ced94c0f_0006 lines 33631-36517

# Chunk Research: chunk_1d22ced94c0f_0006

Source path: `sources/linux/tools/testing/radix-tree/maple.c`  
Line range: 33631-36517

## Scope

This chunk is the final section of the userspace Maple Tree test harness. It begins in the tail of `check_erase2_sets()` with 64-bit VM-capture erase/regression cases, then defines RCU stress tests, depth-first tree traversal comparison helpers, preallocation and spanning-write tests, duplication tests, miscellaneous farmer/regression test orchestration, and the weak userspace `main()`.

## APIs and Test Entry Points

- `rcu_reader_register(struct rcu_test_struct2 *test)` registers a userspace RCU thread, increments `test->thread_count`, and busy-waits until `test->start` is set.
- `rcu_reader_setup(struct rcu_reader_struct *reader, unsigned int id, struct rcu_test_struct2 *test)` initializes per-reader offsets for modify/delete/toggle/add/next cases across a 10-entry range group.
- `rcu_reader_fwd(void *ptr)` and `rcu_reader_rev(void *ptr)` are pthread reader bodies that iterate Maple Tree ranges forward and backward under `rcu_read_lock()`, validating index/last bounds and permitted old/new values during concurrent writer updates.
- `rcu_stress_fwd()` and `rcu_stress_rev()` are writer loops used by `rcu_stress()`. They repeatedly toggle one range, modify one range, delete one range, and add one previously removed range while readers are active.
- `rcu_stress(struct maple_tree *mt, bool forward)` constructs `RCU_RANGE_COUNT` random ranges, spawns alternating forward/reverse readers, removes the ranges intended to be added later, enables RCU mode, runs either the forward or reverse writer loop, joins readers, and validates the tree.
- `struct rcu_test_struct` plus `eval_rcu_entry()`, `rcu_val()`, `rcu_loop()`, `run_check_rcu()`, `run_check_rcu_slowread()`, and `run_check_rcu_slot_store()` implement a second RCU test family for point loads, advanced iterator loops, slow readers, and expanding slot-store behavior.
- `check_rcu_simulated()` performs single-threaded RCU interleavings with locked writer updates while a reader state is inside an RCU read-side critical section.
- `check_rcu_threaded()` sets up several RCU threaded scenarios, including spanning stores, expanding stores, forward/reverse stress, and slow reader checks.
- `mas_dfs_preorder()` and `check_dfs_preorder()` implement and validate a depth-first preorder traversal of Maple Tree nodes using internal `ma_state` navigation.
- `get_vacant_height()` computes the lowest non-leaf height with free space for a pending write, and `mas_allocated()` counts preallocated nodes in `mas->alloc` and `mas->sheaf`.
- `check_prealloc()` validates `mas_preallocate()`, `mas_wr_preallocate()`, `mas_store_prealloc()`, allocation failure behavior, node popping, and chained preallocations.
- `check_spanning_write()` exercises many spanning store and delete shapes, including sibling/cousin rebalances, full parent nodes, null-boundary expansion, multi-level cases, and 32-bit/64-bit shape differences.
- `check_null_expand()`, `check_nomem()`, `check_locky()`, `check_erase_rebalance()`, `check_mtree_dup()`, `check_spanning_store_height()`, `check_collapsing_rebalance()`, `check_nomem_writer_race()`, and `check_vma_modification()` are focused regression helpers for null coalescing, low-memory paths, locking/lockdep behavior, erase rebalance, tree duplication, height collapse, writer races, and VMA-like range modification.
- `farmer_tests()` is the main local orchestrator for this chunk's test helpers.
- `regression_tests()` currently calls `test_spanning_store_regression()`.
- `maple_tree_tests()` runs regression/farmer tests outside `BENCH`, then runs `maple_tree_seed()` and `maple_tree_harvest()`.
- `main()` initializes the maple tree shim, invokes tests, waits for RCU callbacks, prints leaked allocation count if any, and returns.

## Control Flow

- Lines 33631-33915 finish a long `#if defined(CONFIG_64BIT)` suite of captured VM erase cases. Each case resets or reinitializes `mt`, loads one of `set18` through `set43` via `check_erase2_testset()`, optionally runs a specific query such as `mas_empty_area_rev()`, `mas_find()`, `mas_prev()`, or `mtree_load()`, checks expected state with `MT_BUG_ON()`, validates, and destroys the tree.
- The RCU stress flow has a producer/consumer structure. `rcu_stress()` builds ranges and creates readers first, removes future-add ranges, enables RCU mode, waits briefly for readers, then calls a writer loop. Readers repeatedly scan their assigned 10-range window and tolerate exactly the value transitions scheduled by the writer loop.
- Forward RCU reader control is iterator-based with `mas_for_each()`. It adjusts expected slot index when a delete causes a jump to the flip slot or when an add has not appeared yet and iteration skips to the next slot.
- Reverse RCU reader control is manual with `mas_prev()`. It starts from the end of a 10-range group and decrements while accounting for the same delete/add transitions in reverse.
- `run_check_rcu()` and `run_check_rcu_slowread()` start many reader threads, perform one or many writer stores after a short yield, join readers, and assert that readers observed new values at least once.
- `check_rcu_simulated()` manually interleaves `mas_walk()`, `mas_next()`, and `mas_prev()` with locked stores to check that reader states under RCU see either the old or intended new slot after exact, partial, wider-than-entry, whole-node, and whole-tree overwrites.
- `mas_dfs_preorder()` is a state-machine traversal. From `ma_start` it calls `mas_start()`. Otherwise it descends through slots until a leaf or exhausted child range is reached, then ascends via parent slots until it can continue or reaches root, updating `mas->min` and `mas->max` from pivots before returning each visited node.
- `build_full_tree()` repeatedly finds the largest range in a subtree, splits it by storing over half the range, and continues until all nodes at the requested height are full or no further split is possible.
- `check_erase_rebalance()` builds a full tree, expands it to height 5, edits specific nodes into a known occupancy shape, then erases a range intended to trigger a formerly over-aggressive rebalance path.
- `check_mtree_dup()` exercises `mtree_dup()` across root-only, invalid argument, full-tree, normal-tree, and simulated allocation failure cases, using `compare_tree()` for structural equality.
- `farmer_tests()` sequences most of the test helpers on a reusable `DEFINE_MTREE(tree)`, generally using `mt_init_flags()`, calling a helper, and then destroying the tree.

## State and Data

- The tail of `check_erase2_sets()` depends on static test arrays `set18` through `set43` declared earlier in the same function/file. It also toggles simulated allocation behavior through `mt_set_non_kernel()`.
- `struct rcu_test_struct2` tracks the shared RCU stress tree, start/stop flags, reader count, observation counters, pause timing, per-range start/end arrays, and a dump mutex.
- `struct rcu_reader_struct` derives five offsets from each reader id: `mod`, `del`, `flip`, `add`, and `next`. These offsets define the expected concurrent mutation pattern for a 10-entry window.
- `struct rcu_test_struct` holds the second RCU suite's target tree, expected old/new entries, range bounds, sleep timings, observation counters, and a mutex to serialize error dumps.
- `MA_STATE` objects carry mutable traversal and write cursors. This chunk frequently mutates `mas.index`, `mas.last`, `mas.min`, `mas.max`, `mas.offset`, `mas.node`, `mas.status`, and allocation fields.
- Tree flags are part of the tested state. The chunk switches among plain flags, `MT_FLAGS_ALLOC_RANGE`, `MT_FLAGS_USE_RCU`, and `MT_FLAGS_LOCK_EXTERN`, and uses `mt_set_in_rcu()`/`mt_clear_in_rcu()` for RCU-mode behavior.
- Simulated memory pressure uses `mt_set_non_kernel()` and `GFP_NOWAIT`/`GFP_ATOMIC` paths to force or detect `-ENOMEM`.
- `compare_node()` intentionally masks pointer address bits out of parents and child slots before comparing copied `struct maple_node` contents, so the state comparison focuses on shape, type/tag bits, pivots, gaps, and metadata rather than allocation addresses.

## Dependencies

- Maple Tree public-style APIs used here include `mt_init_flags()`, `mtree_store()`, `mtree_store_range()`, `mtree_insert()`, `mtree_insert_range()`, `mtree_load()`, `mtree_destroy()`, `__mt_destroy()`, `mtree_dup()`, `mtree_empty()`, `mtree_lock()`, `mtree_unlock()`, `mt_validate()`, `mt_height()`, `mt_set_in_rcu()`, `mt_clear_in_rcu()`, and `mt_in_rcu()`.
- Advanced Maple state APIs include `mas_set()`, `mas_set_range()`, `__mas_set_range()`, `mas_reset()`, `mas_start()`, `mas_walk()`, `mas_for_each()`, `mas_next()`, `mas_prev()`, `mas_next_range()`, `mas_prev_range()`, `mas_next_sibling()`, `mas_ascend()`, `mas_descend()`, `mas_node_walk()`, `mas_store()`, `mas_store_gfp()`, `mas_store_prealloc()`, `mas_preallocate()`, `mas_wr_preallocate()`, `mas_nomem()`, `mas_destroy()`, `mas_erase()`, `mas_empty_area_rev()`, `mas_find()`, `mas_pop_node()`, and helpers such as `mas_data_end()`, `mas_mt_height()`, `mas_is_err()`, `mas_is_span_wr()`, and `mas_is_none()`.
- Internal node helpers include `mte_is_leaf()`, `mte_is_root()`, `mte_parent()`, `mte_parent_slot()`, `mte_node_type()`, `mte_to_node()`, `mas_get_slot()`, `ma_pivots()`, `ma_slots()`, `ma_is_leaf()`, `ma_is_root()`, `mas_safe_pivot()`, `mas_safe_min()`, `ma_parent_ptr()`, `ma_free_rcu()`, `mt_alloc_one()`, `mt_mk_node()`, `mas_mn()`, `mas_root()`, `xa_is_node()`, and `mt_slot_count()`.
- Test/assertion dependencies include `MT_BUG_ON()`, `MAS_BUG_ON()`, `BUG_ON()`, `check_load()`, `check_seq()`, `check_rev_seq()`, `mtree_test_store_range()`, `mtree_test_erase()`, `mt_dump()`, `mt_dump_dec`, and `mt_dump_hex`.
- Concurrency and userspace test dependencies include pthreads, `pthread_create()`, `pthread_join()`, `pthread_mutex_init()`, `pthread_mutex_trylock()`, `rcu_register_thread()`, `rcu_unregister_thread()`, `rcu_read_lock()`, `rcu_read_unlock()`, `rcu_barrier()`, `usleep()`, `uatomic_inc()`, `srand()`, `rand()`, and `time()`.
- Allocation and value dependencies include `GFP_KERNEL`, `GFP_NOWAIT`, `GFP_ATOMIC`, `ULONG_MAX`, `xa_mk_value()`, `MAPLE_32BIT`, `CONFIG_64BIT`, `MAPLE_NODE_MASK`, `MA_ROOT_PARENT`, `MA_ERROR()`, and `kmem_cache_sheaf_size()`.

## Risks and Edge Cases

- The chunk is heavily regression-oriented: many tests encode exact historical failure shapes in comments, such as missed gaps in reverse walking, infinite loops in `mas_prev()`, incorrect gap movement through empty nodes, off-by-one gap calculation, retry/rebalance parent pivot corruption, and deleting empty or end nodes.
- RCU tests rely on timing (`usleep(5)`, `usleep(test->pause)`) and observation counters. Slow or different schedulers may affect whether a reader observes a transient update, though the loops are long enough to make that likely.
- `rcu_stress()` appears to wait while `test.thread_count > ARRAY_SIZE(readers)`, which is unusual because the count starts at zero and readers increment it. This visible condition does not wait for all readers to register; if intentional, the brief sleep is the only startup delay.
- The reader validation code allows only specific old/new values for modified or toggled ranges. Any additional Maple Tree behavior that exposes intermediate nulls or partially coalesced ranges under RCU would trip hard assertions.
- `compare_node()` compares copied `struct maple_node` memory after masking pointer address bits. Any uninitialized padding or metadata not normalized by the copy/mask path could cause false structural mismatch.
- `build_full_tree()` can become expensive at higher heights and explicitly documents that height should not exceed 3 for normal duplication testing, although `check_erase_rebalance()` uses height 4 and then expands to height 5 for a targeted case.
- Many helpers assume lock state conventions. Some functions lock internally, while `check_collapsing_rebalance()` calls `mtree_unlock(mt)` without locking inside the visible function, implying the caller or preceding behavior must have established lock ownership or that this is relying on hidden Maple Tree state behavior.
- Several tests are architecture-gated or architecture-sensitive. Expected DFS node counts and boundary values differ for `MAPLE_32BIT`, while RCU simulated/threaded tests and VM-capture erase cases are skipped or included based on `CONFIG_64BIT`.
- Low-memory tests manipulate global/non-kernel allocation simulation with `mt_set_non_kernel()` and callback hooks with `mt_set_private()`/`mt_set_callback()`. Failure to reset those globals would contaminate later tests; this chunk mostly resets them, but cross-chunk initialization and cleanup semantics matter.
- `check_mtree_dup()` allocation-failure setup has a visible suspicious loop: `for (i = 0; i < 30; i += 3)` stores using `j`, not `i`, after prior loops. This may intentionally reuse the last `j`, but it is a maintenance risk and should be reviewed in whole-file context.
- `check_vma_modification()` calls `mt_dump(mt, mt_dump_hex)` during the simulated VMA modification path, producing output during `farmer_tests()` on 64-bit builds.

## Unresolved Cross-Chunk References

- The start of `check_erase2_sets()` and definitions of `set18` through `set43` are above this chunk. This chunk only shows their use and the regression assertions associated with those arrays.
- `struct rcu_test_struct2`, `struct rcu_test_struct3`, `struct rcu_reader_struct`, `RCU_RANGE_COUNT`, and `RCU_MT_BUG_ON()` are defined near the top of the file, outside this chunk.
- Core Maple Tree implementation and many internal helpers come from included files near the top of `maple.c`: `test.h`, `../shared/maple-shim.c`, and `../../../lib/test_maple_tree.c`.
- `check_erase2_testset()`, `check_erase_testset()`, `check_seq()`, `check_rev_seq()`, `check_load()`, and `mtree_test_store_range()` are defined earlier or in included helpers.
- `maple_tree_seed()` and `maple_tree_harvest()` are called by `maple_tree_tests()` but are defined outside this chunk.
- `test_kmem_cache_bulk()` is declared `extern` in this chunk and implemented elsewhere.
- The correctness of `mt_set_private()`, `mt_set_callback()`, and the callback-triggered race in `check_nomem_writer_race()` depends on allocation-failure/callback machinery outside this visible range.
- The weak `main()` assumes initialization and allocation accounting state from earlier code, especially `maple_tree_init()` and global `nr_allocated`.


# Research: sources/linux/tools/testing/selftests/kvm/lib/sparsebit.c

## Purpose
Implements the KVM selftests sparse bit-array library for a 64-bit index space. It provides memory-efficient tracking for sparse and nearly-full bit sets, used by VM memory helpers to record valid, mapped, unused, or protected pages without allocating a dense bitmap.

## Important APIs/Data Structures
- `struct sparsebit` owns a binary search tree root and `num_set`, where `num_set == 0` can mean either none set or all set depending on whether a root exists.
- `struct node` stores an aligned 32-bit `mask` at `idx` plus a contiguous `num_after` run after the mask; parent/left/right fields form the unbalanced search tree.
- Public allocation and copy APIs are `sparsebit_alloc()`, `sparsebit_free()`, and `sparsebit_copy()`.
- Query APIs include `sparsebit_is_set()`, `sparsebit_is_clear()`, `sparsebit_is_set_num()`, `sparsebit_is_clear_num()`, `sparsebit_any_set()`, `sparsebit_all_set()`, `sparsebit_first_set()`, `sparsebit_next_set()`, `sparsebit_first_clear()`, and range search helpers.
- Mutation APIs include `sparsebit_set()`, `sparsebit_clear()`, `sparsebit_set_num()`, `sparsebit_clear_num()`, `sparsebit_set_all()`, and `sparsebit_clear_all()`.
- Diagnostic APIs are `sparsebit_dump()` and `sparsebit_validate_internal()`; the `FUZZ` block adds a standalone fuzz harness.

## Control Flow
Node helpers walk the tree in sorted index order, find nodes covering an index, add nodes on mask boundaries, remove nodes, split contiguous runs into mask-addressable nodes, and reduce neighboring nodes back into canonical form. Single-bit mutations go through `bit_set()` or `bit_clear()`, which call `node_split()` as needed, update the mask and `num_set`, then call `node_reduce()`. Range set/clear handles unaligned leading and trailing bits one-by-one, while whole-mask middle ranges are represented by one node plus `num_after` and by removing covered interior nodes. Iteration searches for the next node or next clear gap, with 0 used as the sentinel for "none after previous".

## Dependencies
Includes `test_util.h`, `sparsebit.h`, `<limits.h>`, and `<assert.h>`. It depends on libc allocation/stdio helpers, compiler popcount/ctz builtins, Linux-style integer typedefs from the KVM selftest headers, and `TEST_ASSERT`-style abort behavior indirectly through included utilities.

## Integration Points
Other KVM selftest VM helpers use sparsebits to describe guest virtual pages, physical pages, protected pages, and unused pages. The SEV report file in this group iterates `protected_phy_pages` with sparsebit range helpers, while x86 processor mapping code checks and updates VM sparsebits during page-table construction.

## Risks
The tree is explicitly unbalanced, so adversarial insertion order can degrade lookup and mutation performance. Arithmetic near `2^64 - 1` is intentional but fragile; callers must honor non-wrapping range assertions. `num_set == 0` is overloaded for empty and all-set states, so callers must use `sparsebit_any_set()` or `sparsebit_all_set()` rather than interpreting the count alone. `node_reduce()` only repairs local invariant violations, so incorrect callers can leave nonlocal corruption.

## Test/Build Signals
The file has many internal assertions and a `sparsebit_validate_internal()` checker for structural invariants. A `FUZZ` build mode provides an AFL-friendly driver comparing operations against a simple range log. Normal build signal is successful compilation of the selftest library and downstream KVM tests that exercise VM allocation and page tracking.

# Research: sources/llvm-project/clang/test/CIR/CodeGen/atomic.c

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/atomic.c`
Purpose: exhaustive CIR codegen regression test for C11/GNU atomic builtins, covering direct `_Atomic` objects, `__atomic_*`, `__c11_atomic_*`, legacy `__sync_*`, dynamic memory orders, compare-exchange weak/strong selection, pointer/floating-point atomics, and newer `uinc_wrap`/`udec_wrap`.

- Configuration: runs `clang_cc1` for CIR emission, CIR-to-LLVM emission, and normal LLVM emission on `x86_64-unknown-linux-gnu`; `FileCheck` prefixes are `CIR`, `LLVM`, and `OGCG`.
- Important symbols: globals `g1/g2`; simple setup functions `f1`..`f4`; ordering tests `load`, `store`, `c11_load`, `c11_store`; compare-exchange families `c11_atomic_cmpxchg_*`, `atomic_cmpxchg*`; exchange/fetch families `atomic_fetch_*`, `atomic_*_fetch`, `c11_atomic_fetch_*`; legacy `__sync_*` coverage in `inc_*`, `sub_*`, `or_*`, `xor_*`, `and_*`, `nand_*`, and the large `test_op_and_fetch`.
- Dependencies/integration: validates CIR ops such as `cir.load/store atomic(...)`, `cir.atomic.cmpxchg`, `cir.atomic.xchg`, `cir.atomic.fetch`, `cir.atomic.test_and_set`, `cir.atomic.clear`, plus lowering to LLVM `load/store atomic`, `cmpxchg`, and `atomicrmw`. It also checks semantic mapping from builtin memory-order integers to IR orderings.
- Key behaviors under test: `__ATOMIC_CONSUME` maps to acquire; aggregate atomic loads collapse to integer-width loads; `__atomic_compare_exchange` writes back the old value on failure; dynamic order arguments become `switch`es; pointer atomics sometimes operate on raw integer byte values and sometimes scale by pointee size depending on builtin family; floating compare-exchange bitcasts through integer types.
- Risks: very brittle file due to massive duplication and dependence on exact op spellings, CFG shape, branch direction, and attribute ordering; target/layout assumptions are hard-coded (`align 4/8`, pointer width 64, `struct Pair` as `i64`); dynamic-order switch cases encode numeric ABI constants directly.
- Study notes: split mentally into semantic families: plain atomic load/store, cmpxchg, exchange, fetch-op, legacy `__sync_*`, and dynamic-order dispatch. The main distinction repeatedly checked is “fetch-first” vs “return new value” lowering.

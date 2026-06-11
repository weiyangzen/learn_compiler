# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/quadword-atomics.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/quadword-atomics.c`
Purpose: Verifies 16-byte atomic lowering on PPC64 and feature-dependent lock-free reporting.

Important symbols/configuration: `Q`, `AtomicQ`, `int128_t`; functions `test_load`, `test_store`, `test_add`, `test_xchg`, `test_cmpxchg`, `test_cmpxchg_weak`, `is_lock_free`. Runs vary target CPU and `-mabi=quadword-atomics`.

Dependencies: C11 atomics, i128 IR atomics, optional runtime helper `__atomic_is_lock_free`.

Integration role: Confirms that quadword atomics use native `i128` atomic IR operations and that lock-free queries depend on target/ABI support.

Risks: Hardware capability and ABI flag both matter; AIX needs explicit `-mabi=quadword-atomics` even on pwr8 in this test.

Study notes: `is_lock_free` is the only place where unsupported targets are expected to fall back to a runtime call instead of a constant result.

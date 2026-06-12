# Research: sources/gcc/libitm/testsuite/libitm.c/priv-1.c

## Purpose
Stress-tests proxy privatization safety under the `ml_wt` backend.

## Important APIs/Data Structures
Uses three pthread roles (`writer`, `proxy`, `privatization_user`), aligned globals `x`, `ptr`, `priv_ptr`, a barrier counter, transactional reads/writes, and a `transaction_pure` delay helper. It forces `ITM_DEFAULT_METHOD=ml_wt`.

## Control Flow
The writer may update `*ptr` transactionally while proxy privatizes by moving `ptr` to `priv_ptr` and nulling `ptr`. The user spins transactionally until `priv_ptr` appears, then reads nontransactionally. The invariant `wrote == priv_value` detects missing privatization safety.

## Dependencies
Depends on pthreads, GCC TM syntax, atomic builtins, and the multi-lock STM backend.

## Integration Points
Directly targets `method-ml.cc` snapshot/privatization guarantees and the method-selection logic in `retry.cc`.

## Risks
This is timing-sensitive stress coverage, so failures may be intermittent. It only probes one representative privatization pattern.

## Test/Build Signals
Strongest backend-specific correctness signal in this file set for `ml_wt`.

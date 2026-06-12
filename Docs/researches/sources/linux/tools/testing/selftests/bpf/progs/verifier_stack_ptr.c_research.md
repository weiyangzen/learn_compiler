# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_stack_ptr.c

## Purpose
This file verifies `PTR_TO_STACK` arithmetic, bounds, alignment, stack-size limits, and behavior when stack-pointer-derived values are stored through narrow writes. It covers normal stack store/load, invalid offsets, mixed register/immediate arithmetic, and `may_goto` stack accounting.

## Important APIs/Data Structures
The file defines `MAX_ENTRIES`, `struct test_val`, and `map_array_48b`, an array map used by the pointer-byte-store test. Most programs are `SEC("socket")` naked assembly; one map test is `SEC("tc")`. Conditional `__BPF_FEATURE_MAY_GOTO` sections split JIT and non-JIT expectations. Constants include `INT_MIN`, `SHRT_MIN`, and `SHRT_MAX`.

## Control Flow
Tests derive pointers from `r10`, add immediate or register offsets, write stack bytes or words, reload, and return observed values. High-bound tests probe offsets at and above `fp`, while low-bound tests probe the `-512` stack limit and far negative offsets. Mixed arithmetic tests combine immediate and register additions before stack access. The map test stores low bytes of `r10` and a copied `r9` into a map value to confirm equivalent pointer-byte behavior. The `may_goto` tests verify extra stack accounting with and without JIT.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<limits.h>`, and `bpf_misc.h`. It depends on verifier stack pointer range analysis, alignment checking, unprivileged pointer arithmetic restrictions, and optional compiler/JIT support for `may_goto`.

## Integration Points
It integrates with verifier stack access validation and map-value stores. It also provides a targeted integration point for JIT-only `may_goto` behavior because the same source has distinct load expectations depending on JIT availability.

## Risks
Stack offset diagnostics are sensitive to verifier formatting and exact arithmetic normalization. The edge cases around `-512`, `0`, very large offsets, and mixed register arithmetic are security-sensitive because accepting an out-of-range stack pointer would allow invalid memory access.

## Test/Build Signals
Passing signals include expected return values such as `0xfaceb00c` and `42`, and expected failures for misalignment, invalid writes above or below the stack, and stack size greater than 512 bytes. For `may_goto`, JITed loading should succeed, while non-JIT loading should fail with an extra-stack-size diagnostic.

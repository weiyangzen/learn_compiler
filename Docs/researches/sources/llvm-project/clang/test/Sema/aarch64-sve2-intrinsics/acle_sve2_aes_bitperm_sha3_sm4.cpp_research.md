# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_aes_bitperm_sha3_sm4.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_aes_bitperm_sha3_sm4.cpp`
Negative Sema test for SVE2-adjacent crypto/bitperm intrinsics when only `+sve` is enabled. `SVE_ACLE_FUNC` toggles overloaded vs fully suffixed ACLE names, and `test(...)` exercises AES (`svaes*`, `svpmull*`), bitperm (`svbdep/svbext/svbgrp` with vector and `_n` scalar forms), SM4, and SHA3 (`svrax1`) across `u8/u16/u32/u64` and `s64`; it depends on `<arm_sve.h>` and `-verify` diagnostics, integrating with Clang’s target-feature gating for `sve-aes`, `sve-bitperm`, `sve-sm4`, and `sve-sha3`. Main risk is brittleness to exact diagnostic text and the duplicated closing braces in some expected-error comments.

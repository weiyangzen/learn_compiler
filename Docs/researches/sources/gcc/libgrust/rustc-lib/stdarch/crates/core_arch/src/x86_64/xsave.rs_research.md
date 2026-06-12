# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/xsave.rs

## Purpose
This file exposes `XSAVE`-family state save/restore intrinsics for `x86_64`, including optimized, compacted, and supervisor-state variants.

## Important APIs/Data Structures
The public APIs are `_xsave64`, `_xrstor64`, `_xsaveopt64`, `_xsavec64`, `_xsaves64`, and `_xrstors64`. Each accepts a raw pointer plus a `u64` mask and forwards to an LLVM-linked extern that takes the high and low 32-bit halves separately. The commented-out tests define a 64-byte-aligned `XsaveArea` with a 2560-byte backing buffer.

## Control Flow
Each wrapper splits the `u64` mask into `(hi, lo)` with shifts and casts, then calls the corresponding LLVM intrinsic. There is no validation logic in the wrappers themselves. The only larger flow in the file is the commented-out test block, which would perform save/restore/save round trips for multiple instruction variants.

## Dependencies
Implementation depends on six LLVM x86 save/restore intrinsics and `stdarch_test::assert_instr` in test builds. The disabled tests would also depend on `stdarch_test::simd_test`.

## Integration Points
The module is re-exported from `x86_64/mod.rs`. It complements the smaller `fxsr` module for broader extended-state management and is tied closely to external XSAVE area layout rules and CPU configuration state.

## Risks
The API is highly sensitive to pointer alignment, buffer sizing, active XCR0/IA32_XSS state, and CPU feature availability. The fact that the runtime tests are commented out because they fail under Intel SDE is an important risk signal: semantic coverage exists conceptually but is disabled in practice.

## Test/Build Signals
All public wrappers are target-feature gated and have instruction assertions. The large test module is fully commented out with a FIXME referencing failing Intel SDE behavior, so current local validation is codegen-centric rather than end-to-end behavioral.

# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/xsave.rs

## Purpose
This module exposes XSAVE-family state save/restore intrinsics and XCR accessors. It bridges Rust stdarch APIs to LLVM x86 intrinsics for processor extended-state management, including `xsave`, `xrstor`, `xsaveopt`, `xsavec`, `xsaves`, `xrstors`, and `xsetbv`, plus inline-assembly-based `xgetbv`.

## Important APIs/Data Structures
- Save/restore APIs:
  - `_xsave`, `_xrstor`
  - `_xsaveopt`, `_xsavec`
  - `_xsaves`, `_xrstors`
- Control-register APIs:
  - `_xsetbv`
  - `_xgetbv`
  - `_XCR_XFEATURE_ENABLED_MASK` constant for XCR index `0`
- The APIs take raw pointers to XSAVE areas and `u64` state masks, which the wrappers split into high/low `u32` halves for LLVM.
- The test module defines a 64-byte-aligned `XsaveArea` of 2560 bytes to represent a maximally sized save buffer for current test assumptions.

## Control Flow
- Public save/restore functions are shallow wrappers:
  - Accept a `u64` mask.
  - Split it into `(hi, lo)` `u32` values.
  - Call the matching LLVM intrinsic with the raw pointer and split mask.
- `_xsetbv` follows the same split-mask pattern for writing an XCR.
- `_xgetbv` is different: it uses inline assembly `xgetbv` with `ecx` input and collects `eax`/`edx` into a `u64`.
- No wrapper performs pointer alignment checks, buffer-size checks, or privilege checks; those are entirely the caller’s responsibility.

## Dependencies
- Declares LLVM-linked functions `llvm.x86.xsave`, `llvm.x86.xrstor`, `llvm.x86.xsetbv`, `llvm.x86.xsaveopt`, `llvm.x86.xsavec`, `llvm.x86.xsaves`, and `llvm.x86.xrstors`.
- Uses `stdarch_test::{assert_instr, simd_test}` under tests.
- Relies on `llvm_asm!` for `_xgetbv`, which is notable because the rest of the file uses normal extern LLVM bindings.

## Integration Points
- This module is part of the x86 stdarch surface for low-level runtime, OS, or virtualization code that manages architectural extended state.
- It integrates with CPU configuration state through XCR0 and, for `xsaves`/`xrstors`, with `IA32_XSS`.
- The test-side `XsaveArea` abstraction exists only locally; production callers must provide their own correctly aligned and sufficiently sized save buffers.

## Risks
- These APIs are high risk by design: they manipulate processor state, require exact buffer layout and 64-byte alignment, and can fault if used with unsupported features or invalid masks.
- `_xsetbv` is privileged in many environments; the test suite explicitly avoids executing it even though the wrapper is exported.
- Several tests are commented out because of stdarch issue `#209`, which suggests historical instability around validating full save/restore behavior.
- `xsavec` is skipped under Intel SDE because of a suspected emulator bug, so one of the few active end-to-end tests is environment-dependent.
- The use of `llvm_asm!` for `_xgetbv` makes this file more backend-sensitive than a pure-intrinsic wrapper.

## Test/Build Signals
- Active tests are limited: `xgetbv_xsetbv` validates read stability without attempting privileged writes, and `xsavec` performs a save/restore/save round-trip when not under Intel SDE.
- Full tests for `_xsave`, `_xsaveopt`, and `_xsaves` are present but commented out with references to issue `#209`.
- `assert_instr` annotations are present on all public wrappers, giving codegen coverage even where runtime coverage is intentionally suppressed.
- The explicit `#[repr(align(64))]` in test data is a strong build/runtime signal that alignment is a hard contract for this API family.

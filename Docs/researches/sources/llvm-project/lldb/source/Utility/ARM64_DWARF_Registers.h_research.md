# Research: sources/llvm-project/lldb/source/Utility/ARM64_DWARF_Registers.h

## Purpose
`ARM64_DWARF_Registers.h` defines LLDB's ARM64 DWARF register-number constants. It gives symbolic names for general-purpose, system, predicate, SIMD/vector, and SVE registers.

## Important APIs and data structures
- The constants live in namespace `arm64_dwarf`.
- General registers include `x0` through `x31`, with aliases `fp = x29`, `lr = x30`, and `sp = x31`.
- `pc`, `elr_mode`, `ra_sign_state`, and thread-pointer registers occupy numbers 32 through 39.
- SVE-related constants include `vg`, `ffr`, predicate registers `p0` through `p15`, SIMD `v0` through `v31`, and scalable vector `z0` through `z31`.

## Control flow
This header contains no executable control flow. It is a guarded enum definition used at compile time by register mapping code.

## Dependencies
The header includes `lldb/lldb-private.h` and otherwise depends only on C++ enum semantics. Include guards prevent duplicate definitions.

## Integration points
ARM64 register-context, unwind, debug-info, and expression code can use these constants to translate DWARF register numbers into LLDB register numbers or architecture register names. The namespace prevents collision with other architectures' register constants.

## Risks
Register-number drift would break DWARF unwind/debug-info interpretation. Comments contain non-ASCII accent-like characters in SVE descriptions, which is harmless for compilation but can matter for tooling that assumes ASCII comments. Reserved gaps must remain aligned with the ABI/debug-info numbering.

## Test/build signals
Build tests should include this header in ARM64 register mapping code. Behavioral tests should validate DWARF-to-LLDB mappings for `fp`, `lr`, `sp`, `pc`, SIMD, predicate, and SVE registers.

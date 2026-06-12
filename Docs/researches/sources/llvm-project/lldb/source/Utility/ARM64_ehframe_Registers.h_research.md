# Research: sources/llvm-project/lldb/source/Utility/ARM64_ehframe_Registers.h

## Purpose
`ARM64_ehframe_Registers.h` defines ARM64 register numbers used in `.eh_frame` unwind information. The file states that these should match DWARF register numbers.

## Important APIs and data structures
- Constants live in namespace `arm64_ehframe`.
- General registers run from `x0` through `x28`, followed by `fp`, `lr`, `sp`, and `pc`.
- System and state registers include `elr_mode`, `ra_sign_state`, and thread-pointer registers.
- SVE and vector constants cover `vg`, `ffr`, `p0` through `p15`, `v0` through `v31`, and `z0` through `z31`.

## Control flow
This is a compile-time enum header with no runtime control flow.

## Dependencies
The header has include guards and no explicit includes. It depends on consumers including it in contexts where plain enum constants are acceptable.

## Integration points
EH-frame unwind parsers and ARM64 register mapping code use these constants when translating unwind rules into concrete register locations. The namespace separates EH-frame names from DWARF names even though numbering is intended to match.

## Risks
Any mismatch with DWARF numbering or the platform ABI would corrupt unwinding. The header uses generic names like `fp`, `lr`, `sp`, and `pc` inside the namespace; consumers should avoid `using namespace arm64_ehframe` in broad scopes to prevent name collisions. Comments contain non-ASCII accent-like characters in SVE descriptions.

## Test/build signals
Tests should compare key EH-frame constants against expected ARM64 DWARF values and validate unwinding rules for frame pointer, link register, stack pointer, PC, and SVE/vector registers. Build coverage should include EH-frame parser users.

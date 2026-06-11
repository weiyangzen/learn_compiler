# Research: sources/llvm-project/clang/test/CodeGenCXX/poly-unsigned.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/poly-unsigned.cpp`
Purpose: checks sign/zero extension behavior when converting NEON polynomial scalar types across ARM ABIs. Important symbols: `test_poly8(poly8_t) -> poly16_t`; AArch64 expects zero-extension, 32-bit ARM expects sign-extension due to ABI history. Dependencies/integration: `<arm_neon.h>`, target-feature/CPU selection, registered ARM targets. Risks/study notes: small but ABI-critical; comments explain the historical inconsistency.

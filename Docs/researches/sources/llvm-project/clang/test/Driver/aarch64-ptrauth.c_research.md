# Research: sources/llvm-project/clang/test/Driver/aarch64-ptrauth.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-ptrauth.c`
Purpose: very broad test for pointer-authentication-related driver flags, ABI gating, target support, default enablement under Linux `pauthtest`, Darwin partial support, incompatibilities with branch-protection options, and diagnostics for unsupported combinations. Important flags include the many `-fptrauth-*` switches, `-faarch64-jump-table-hardening`, `-mabi=pauthtest`, and branch-protection/sign-return controls. Risk/study: this is the primary spec file for AArch64 PAuth driver policy.

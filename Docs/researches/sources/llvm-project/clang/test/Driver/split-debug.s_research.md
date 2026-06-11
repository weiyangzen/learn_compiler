# Research: sources/llvm-project/clang/test/Driver/split-debug.s

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/split-debug.s`
Purpose: assembly-source counterpart for split-DWARF handling. It checks that GNU-as paths receive `-split-dwarf-output` for `split`, not for `single`, and never on macOS; integration role is assembler-side debug-fission argument forwarding. Risk: output-name derivation and target gating are easy to get wrong because assembly bypasses part of cc1.

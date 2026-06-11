# Research: sources/llvm-project/clang/test/CodeGen/regcall4.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/regcall4.c`
Purpose: same coverage shape as `regcall.c`, but exercising cc1’s `-regcall4` mode and verifying the symbol prefix changes to `__regcall4__`. Important symbols/configuration mirror `regcall.c`: `v1`-`v14`, `hfa*`, `hva*`, and `ret_reg_reused`, with four target triples and the same ABI dimensions under test. Dependencies and integration role are identical except for the driver flag; this exists to prove that the alternate regcall mangling/mode still produces the expected IR ABI. Risk/study notes: the duplication means fixes usually need to stay synchronized with `regcall.c`, and drift between the two files would hide mode-specific regressions.

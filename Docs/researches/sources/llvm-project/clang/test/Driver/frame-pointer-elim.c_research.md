# Research: sources/llvm-project/clang/test/Driver/frame-pointer-elim.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/frame-pointer-elim.c`
Extensive target-policy test for frame-pointer elimination and reservation, covering `-fomit-frame-pointer`, `-fno-omit-frame-pointer`, `-momit-leaf-frame-pointer`, `-mreserve-frame-pointer-reg`, `-pg`, and many OS/arch defaults. Important outputs are normalized `-mframe-pointer={all,none,non-leaf,non-leaf-no-reserve,reserved}` plus warnings/errors on unsupported or conflicting combinations; this is highly ABI/debugging relevant and easy to regress because defaults vary sharply by target.

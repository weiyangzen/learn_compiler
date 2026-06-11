# Research: sources/llvm-project/clang/test/Modules/Inputs/PR28794/Subdir/LibBHeader.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR28794/Subdir/LibBHeader.h`
Includes `LibAHeader.h` and defines the matching placement `operator new` template body returning `0xdead`. Role is out-of-line template definition merge. Risk/study: dummy local `S` ensures nontrivial body.

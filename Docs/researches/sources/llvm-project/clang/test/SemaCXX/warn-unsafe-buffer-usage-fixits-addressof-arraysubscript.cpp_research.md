# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-addressof-arraysubscript.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-addressof-arraysubscript.cpp`
Purpose: verifies rewrites of `&p[i]` after converting `p` to `std::span`, including casts, booleans, function-call arguments, zero index simplification, and pointer subtraction. It also checks suppression when the address expression is passed to a function already marked `[[clang::unsafe_buffer_usage]]` or when overload information is incomplete. Integration role is important because address-of-subscript forms are common bridging points back to raw pointers. Study note: odd subscript spelling (`5[p]`) and multi-declaration unsafe function metadata are both covered.

# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma.cpp`
Warning-mode version of the pragma tests. It confirms opt-out regions suppress unsafe-buffer warnings while unrelated diagnostics like `-Wunused-value` still fire, and that notes attach only to unsuppressed uses. The included helper header is used to prove pragma state crosses textual inclusion correctly.

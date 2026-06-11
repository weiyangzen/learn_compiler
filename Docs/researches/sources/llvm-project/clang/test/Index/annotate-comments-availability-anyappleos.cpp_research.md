# Research: sources/llvm-project/clang/test/Index/annotate-comments-availability-anyappleos.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-comments-availability-anyappleos.cpp`
Comment XML regression for `availability(anyAppleOS, ...)` attributes, verifying generated XML contains both the original “any Apple OS” entry and inferred `macOS` entry. Dependencies include the comment XML schema and Apple target triple; risk is platform-availability expansion logic.

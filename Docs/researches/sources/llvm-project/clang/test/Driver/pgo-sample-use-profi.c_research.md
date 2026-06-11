# Research: sources/llvm-project/clang/test/Driver/pgo-sample-use-profi.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/pgo-sample-use-profi.c`
Checks when sample-profile “profi” support is injected. It proves `-fprofile-sample-use` on x86_64 and AArch64 adds `-mllvm -sample-profile-use-profi` by default, and that last-match wins for `-fsample-profile-use-profi` versus `-fno-sample-profile-use-profi`; integration role is mapping high-level PGO flags to backend toggles. Risk is that target defaults or LLVM-option plumbing may change.

# Research: sources/llvm-project/clang/test/Driver/fsanitize-recover.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-recover.c`
Validates expansion and masking rules for `-fsanitize-recover` / `-fno-sanitize-recover` over UBSan and ASan, plus rejection of unsupported entries like `foobar`, `unreachable`, `kernel-address`, and `kernel-hwaddress`. This is a key driver-side set-composition test for recovery semantics.

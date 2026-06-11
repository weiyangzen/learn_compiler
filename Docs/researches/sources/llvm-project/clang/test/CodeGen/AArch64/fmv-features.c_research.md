# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-features.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-features.c`
Purpose: tests raw `"fmv-features"` metadata emission without dependency expansion.
Important symbols/configuration: many `fmv` versions, one intentionally unordered and duplicated feature list `crc+bti+bti+bti+aes+aes+bf16`, a rejected `non_existent_extension`, and `default`.
Dependencies/integration role: checks that mangled names are canonicalized and duplicates removed, while the IR attribute stores the source-level FMV feature list in normalized form such as `"aes,bf16,bti,crc"`.
Risks/study notes: subtle distinction from `fmv-dependencies.c`: here the focus is metadata propagation, not backend feature closure. The unordered-duplicate case is the key normalization example.

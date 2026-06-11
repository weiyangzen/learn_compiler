# Research: sources/llvm-project/clang/test/Preprocessor/embed-reject-device-files-lin.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed-reject-device-files-lin.c`
Purpose: verifies `#embed` rejects Linux device files. Important symbols/configuration: `/dev/urandom`, `/dev/random`, `/dev/zero`, `/dev/null`; `REQUIRES: system-linux`. Dependencies: C23 `#embed` implementation and host file-type checks. Integration role: prevents unsafe/non-deterministic embedding sources. Risks: platform-specific behavior. Study notes: all expected errors use the same “device files are not yet supported” message.

# Research: sources/llvm-project/clang/utils/ABITest/build-and-summarize.sh

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/build-and-summarize.sh`
Purpose: runs a build, ignores build failure for summary continuation, then emits failure summaries.
Important symbols/configuration: calls `build.sh`, redirects build noise to `/dev/null`, runs `../summarize.sh`, writes `fails-x.txt`, prints file contents, and prints failure count via `wc -l`.
Integration role: per-directory wrapper for ABITest runs.
Risks/study notes: swallowing build failures with `|| true` means downstream summaries may mix compilation and execution failures; `fails-x.txt` is the persistent artifact.

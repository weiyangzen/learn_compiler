# Research: sources/llvm-project/clang/test/Analysis/scan-build/Inputs/deduplication/header.h

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/scan-build/Inputs/deduplication/header.h`
Purpose: shared bug source for scan-build deduplication inputs. `foo()` divides by zero via `1 / x` where `x` is always `0`.

Important symbols/configuration: inline function definition in a header ensures both including `.c` files analyze the same bug at the same source location. That source-location identity is the core of the deduplication test.

Dependencies/integration role: used only by the scan-build deduplication harness. It isolates the defect in a shared include rather than duplicating code in each TU.

Risks/study notes: if `foo()` stops being inline-in-header or the location changes, dedup expectations weaken. The simplicity is deliberate.

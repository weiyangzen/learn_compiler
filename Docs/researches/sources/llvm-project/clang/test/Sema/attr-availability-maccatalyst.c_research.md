# Research: sources/llvm-project/clang/test/Sema/attr-availability-maccatalyst.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-maccatalyst.c`
Purpose: direct Mac Catalyst availability test, including app-extension spelling substitution, inheritance from iOS when no Catalyst attr exists, and non-inheritance when explicit Catalyst attrs are present. Important symbols are `f0`..`f9`, `f100`..`f103`, `f202`..`f204`, and helper test functions. Dependencies are Mac Catalyst triples with and without `-fapplication-extension`. Integration role: specifies precedence between `maccatalyst` and `ios` availability attrs and diagnostic text variants for app extensions. Risks/study notes: the no-warning cases are important because explicit platform attrs suppress implicit remapping.

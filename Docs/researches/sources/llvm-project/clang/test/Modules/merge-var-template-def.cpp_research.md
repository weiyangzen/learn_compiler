# Research: sources/llvm-project/clang/test/Modules/merge-var-template-def.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-var-template-def.cpp`
Purpose/role: checks variable template definitions merge properly and do not trigger undefined-internal problems under modules. Important symbols/configuration: includes `b2.h`, takes address `&S<bool, false>::value`, and runs once textually and once with `-Werror=undefined-internal -fmodules-local-submodule-visibility`. Dependencies/integration: `%S/Inputs/merge-var-template-def`. Risks/study notes: address-taking forces actual definition availability, not just declaration merging.

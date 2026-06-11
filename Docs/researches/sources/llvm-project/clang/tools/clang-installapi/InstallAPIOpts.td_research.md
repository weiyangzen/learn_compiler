# Research: sources/llvm-project/clang/tools/clang-installapi/InstallAPIOpts.td

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-installapi/InstallAPIOpts.td`
Purpose: declarative option schema for `clang-installapi`. Important symbols/config: TextAPI output options, verification flags, extra/excluded header inputs, umbrella headers, `X<label>` forwarding, `-optionlist` JSON injection, Xarch/Xplatform/Xproject overrides, and accepted forwarded Clang-style flags like `-D`, `-U`, `-fmodules`, `-iframework`. Dependencies/integration: tablegen expands this into parser tables consumed by `Options.cpp`. Risks/study notes: option categories reflect the tool’s three-way split between driver behavior, header selection, and forwarded frontend/linker-like configuration.

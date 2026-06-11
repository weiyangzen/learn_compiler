# Research: sources/llvm-project/clang/include/clang/Basic/Builtins.def

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Builtins.def`
- Purpose: documents the legacy builtin database encoding format for type strings and attribute strings.
- Important symbols/configuration: one-character type codes (`v`, `i`, `V`, `q`, `Q`, etc.), prefix modifiers (`L`, `LL`, `U`, `I`, etc.), postfix qualifiers (`*`, `&`, `C`, `D`, `R`), and builtin attribute codes (`n`, `r`, `U`, `c`, `t`, `F`, `f`, `h`, `p:{num}:`, `E`, `G`, etc.).
- Dependencies/integration: `Builtins.h` query helpers parse these encoded strings with `strchr` and related logic; newer `.td` files still target this conceptual encoding.
- Risks/study notes: comments say this is transitional documentation until all databases are TableGen-converted. The encoding is dense and brittle: parser/query code and database generators must remain exactly in sync.

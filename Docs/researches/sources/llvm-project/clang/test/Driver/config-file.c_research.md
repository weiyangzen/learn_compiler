# Research: sources/llvm-project/clang/test/Driver/config-file.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/config-file.c`
- Purpose: positive config-file behavior test suite covering search dirs, explicit/full-path configs, nested configs, precedence, multiple configs, and link-only option placement.
- Important config: `--config-system-dir`, `--config-user-dir`, `config-1/2/2a/4/6.cfg`, linker-input config `config-l.cfg`, and checks that `-lm`, `-Bstatic`, `-lhappy` only appear during link steps.
- Integration role: major spec test for config expansion and argument insertion ordering.
- Risks/study notes: especially useful for studying that user-dir precedes system-dir and that linker inputs from config files are deferred to the link phase only.

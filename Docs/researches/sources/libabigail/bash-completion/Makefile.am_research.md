# Research: sources/libabigail/bash-completion/Makefile.am

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/bash-completion/Makefile.am`
- Purpose: distribution manifest for shell completion scripts.
- Important configuration: `EXTRA_DIST` lists completion files for major tools (`abidiff`, `abidw`, `abilint`, `abipkgdiff`, `fedabipkgdiff`, etc.); install directives are currently commented out.
- Dependencies: Automake only; runtime installation path is not active in this file.
- Integration role: ensures completion scripts are included in source tarballs even if not installed by default.
- Risks: `#if ENABLE_BASH_COMPLETION` / `#endif` are comments, not Automake conditionals, so the files are always distributed; installation remains disabled.
- Study notes: this file is packaging-oriented, not logic-heavy.

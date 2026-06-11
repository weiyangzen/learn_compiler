# Research: sources/libabigail/include/Makefile.am

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/include/Makefile.am`
- Purpose: Automake install manifest for public libabigail headers.
- Important configuration: `pkginclude_HEADERS` lists the stable/public API surface; `abg-ctf-reader.h` and `abg-btf-reader.h` are conditional on `CTF_READER` and `BTF_READER`; `abg-version.h.in` is extra-dist input.
- Dependencies: Automake conditionals set by `configure.ac`.
- Integration role: defines what downstream consumers receive as installed headers and which optional front-end APIs are exposed.
- Risks: header list is manually curated, so new public headers must be added here explicitly.
- Study notes: this file is the quickest inventory of intended public API modules.

# Research: sources/libabigail/tests/data/Makefile.am

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/Makefile.am`
Large Automake fixture manifest for libabigail tests: `EXTRA_DIST` enumerates source snippets, prebuilt `.o/.so/.abi/.xml` artifacts, suppression files, headers, tar/rpm/deb packages, and BTF/CTF/DWARF inputs. Its integration role is packaging test data into the distribution; the main risks are manual drift, duplicated entries, and hidden coupling between test drivers and specific binary/debug-format fixtures.

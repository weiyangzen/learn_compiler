# Research: sources/libabigail/tests/data/test-read-common/PR26261/Makefile

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-common/PR26261/Makefile`
Purpose: build recipe for the PR26261 multi-TU canonicalization fixture. Important config is `CFLAGS=-Wall -g -gctf`, object list expansion, and separate `cleanobjs`/`cleanexe`; integration role is producing one executable from three C translation units with CTF enabled.

# Research: sources/libabigail/tests/data/test-diff-filter/test-PR29811-unknown-size-array-dwarf-ctf.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test-PR29811-unknown-size-array-dwarf-ctf.c`
Cross-debug-format unknown-size-array fixture. It declares `extern unsigned int is_basic_table[];` then defines it with one element, and comments require one DWARF and one CTF build. Integration role: consistency across debug backends for flexible/unknown array representation.

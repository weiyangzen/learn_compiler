# Research: sources/libabigail/tests/data/test-abidiff/test-crc-2.xml

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-crc-2.xml`
XML ABI fixture for CRC/modversions handling. It models one kernel module corpus with ELF symbol CRCs for exported functions/variables plus a very large DWARF-derived type graph rooted in `__this_module`, `module`, and related Linux kernel structs; integration role is exercising `abidiff` parsing of `crc=` attributes and mixed symbol/type correlation via `elf-symbol-id`. Risk/study note: most content is generated ABI state, so the signal is the small exported-symbol set and the presence of CRC-bearing symbol records, not the bulk kernel type inventory.

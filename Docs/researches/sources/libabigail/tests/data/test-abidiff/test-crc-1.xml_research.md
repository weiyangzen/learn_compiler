# Research: sources/libabigail/tests/data/test-abidiff/test-crc-1.xml

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-crc-1.xml`
Purpose: counterpart to `test-crc-0.xml` where the exported ELF symbols now carry explicit `crc='0x…'` attributes. The corpus path, architecture, exported symbol set, and the enormous ABI/type graph remain textually the same, so the intended delta is metadata-only on `exported_function`, `exported_function_gpl`, `exported_variable`, and `exported_variable_gpl`. Integration role is to verify that abidiff can read and compare Linux modversion CRCs independently of the rest of the ABI graph. Risk/study note: because the rest of the XML is effectively duplicated, failures should be interpreted as CRC-field comparison or symbol-table association issues, not structural ABI mismatches.

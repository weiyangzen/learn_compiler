# Research: sources/llvm-project/clang/test/SemaOpenACC/device_type_valid_values.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/device_type_valid_values.c`
- Purpose: Validates accepted architecture identifiers for `device_type`/`dtype` across many OpenACC directives.
- Key symbols/config: Positive coverage uses `*`, `default`, `nvidia`, `acc_device_nvidia`, `radeon`, `host`, and `multicore` on compute, data, init/shutdown/set/update, loop, and routine directives. Negative cases verify exact invalid-value diagnostics, including multiple invalid identifiers in one clause.
- Integration/risk/study notes: This is the canonical accepted-value list for device-type parsing. It also shows case-insensitive matching in successful paths and precise per-token diagnostics in failing multi-identifier lists.

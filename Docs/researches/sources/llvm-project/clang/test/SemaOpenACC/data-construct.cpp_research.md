# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct.cpp`
- Purpose: Broad construct-level Sema coverage for `data`, `enter data`, `exit data`, and `host_data`.
- Key symbols/config: `HasStmt` checks which directives require a following statement; `AtLeastOneOf` checks required clause sets per directive; `DataRules` enforces clause ordering after `device_type`; `HostDataRules` exercises host-data variable rules; `HasMembers` probes `this`/member handling in `use_device`.
- Integration/risk/study notes: This is the umbrella behavioral test for data-family constructs, stitching together minimum-clause, stmt-vs-no-stmt, and host-data operand rules. It is a good index file for understanding what the narrower clause tests are protecting.

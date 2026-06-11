# Research: sources/llvm-project/clang/test/CodeGen/hwasan-new-pm.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hwasan-new-pm.c`
Purpose: ensures both HWASan and KHWASan still mark functions under the new pass manager at `O0` and `O1`. The only symbol is `foo`, and the check is simply that the emitted function carries `sanitize_hwaddress`. Dependencies are sanitizer pipeline hookup and pass-manager selection. Integration role is build-system/pipeline coverage rather than code-shape detail.

# Research: sources/llvm-project/clang/test/VFS/parse-errors.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/parse-errors.c`
Purpose: aggregates negative tests for overlay parsing/schema validation using the malformed/invalid input files. Each RUN line targets a specific failure mode: syntax error, missing key, unknown key/value, invalid redirect kind, mutually exclusive keys, and malformed indentation. Integration role is error-message coverage for the VFS parser.

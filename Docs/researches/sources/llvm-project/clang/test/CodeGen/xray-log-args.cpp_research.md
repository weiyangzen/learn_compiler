# Research: sources/llvm-project/clang/test/CodeGen/xray-log-args.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-log-args.cpp`
Regression ensuring `[[clang::xray_log_args(1)]]` only takes effect when paired with effective instrumentation (`foo` yes, `bar` no). Integration role is validating source-attribute constraints rather than event lowering.

# Research: sources/llvm-project/clang/test/PCH/ocl_types.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/ocl_types.h`
Purpose: seeds OpenCL builtin image/sampler/event/pipe types into a PCH consumer. It defines a web of typedef aliases for OpenCL opaque types, conditionally extends coverage for OpenCL 2.0+ features, enables one extension pragma, and declares pipe-taking functions. Risk is target/language-mode-sensitive builtin types not surviving serialization consistently.

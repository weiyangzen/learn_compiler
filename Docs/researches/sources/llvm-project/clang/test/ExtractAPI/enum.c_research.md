# Research: sources/llvm-project/clang/test/ExtractAPI/enum.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/enum.c`
Comprehensive C enum extraction test covering named enums, fixed underlying type syntax, anonymous enums, enumerator doc comments, and `memberOf` relationships. Key expectations are `Vehicle` serialized as `unsigned int`, `Direction` as `unsigned char`, anonymous enumerators getting standalone path components, and trailing `///<` docs attaching to `Train`; the unavailable `enum` bodies themselves are reduced to declaration summaries in JSON. Risk: anonymous-enum USRs (`c:@Ea@...`) and comment ranges are implementation-specific and can shift with parser/doc handling changes.

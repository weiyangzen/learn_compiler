# Research: sources/llvm-project/clang/test/Driver/avr-link-nostdlib-nodefaultlibs.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/avr-link-nostdlib-nodefaultlibs.c`
- Purpose: smoke test that AVR driver flow still works with `-nostdlib` and `-nodefaultlibs`.
- Key coverage: only requires successful `-###` compilation for `int main()`.
- Dependencies/integration: `%clang`, `-save-temps`, `-mmcu=atmega328`, `FileCheck`.
- Risks/study notes: this does not validate exact linker args, only that suppressing default runtime libraries does not break the pipeline.

# Research: sources/llvm-project/clang/test/Driver/no-integrated-as.s

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/no-integrated-as.s`
- Purpose: assembly-source version of the previous test.
- Important configuration: with `-no-integrated-as -c`, output should reference the `.s` file name; XFAIL on Windows MSVC and PS5.
- Dependencies/integration: ensures assembly inputs take the external assembler path.
- Risks/study notes: very small filename-presence check.

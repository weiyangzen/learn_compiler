# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-simple-stream.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-simple-stream.h`
Simplified stdio system-header stub. It defines `FILE`, common stream functions (`fopen`, `fread`, `fgetc`, `fclose`, `exit`) and a fake wrapper type `FileStruct` consumed by `fakeSystemHeaderCall`. Tests use it to validate file-stream and system-header escape behavior without depending on real libc headers.

# Research: sources/llvm-project/clang/tools/scan-build/bin/scan-build.bat

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build/bin/scan-build.bat`
Windows batch shim forwarding to Perl `scan-build`. Its only role is launch indirection for installed Windows environments. Risk: assumes Perl and the script name are discoverable via `-S`.

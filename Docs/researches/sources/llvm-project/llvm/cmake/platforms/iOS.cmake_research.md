# Research: sources/llvm-project/llvm/cmake/platforms/iOS.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/platforms/iOS.cmake`
Purpose: iOS toolchain file that discovers SDK and Apple binutils via `xcodebuild`/`xcrun`. Important configuration: sets Darwin system name/version, marks compiler checks as working, resolves `CMAKE_OSX_SYSROOT`, and populates `CMAKE_C/CXX_COMPILER`, `AR`, `RANLIB`, `STRIP`, `DSYMUTIL`, `LIBTOOL`, `CODESIGN`, `CODESIGN_ALLOCATE`. Dependencies: Xcode command-line tools. Integration role: bootstrap cross-compilation for iOS-targeted LLVM builds. Risks: assumes `iphoneos` SDK and local Apple tooling; limited policy/config sophistication compared with newer multi-arch Apple toolchain files. Study notes: mostly tool discovery, not flag construction.

# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/SimpleInternalSPI.h

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/SimpleInternalSPI.h`
Purpose: minimal SPI header declaring an ObjC exception-capable class. Important symbol: `SimpleInternalSPI : NSObject` with `objc_exception`. Dependencies: Foundation. Integration: gives InstallAPI a private/SPI-only declaration distinct from public/internal API cases. Risk/study: tiny file, but attribute/class-name presence affects emitted symbol surface.

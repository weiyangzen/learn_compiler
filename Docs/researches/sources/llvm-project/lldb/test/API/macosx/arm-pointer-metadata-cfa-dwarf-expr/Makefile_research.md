# Research: sources/llvm-project/lldb/test/API/macosx/arm-pointer-metadata-cfa-dwarf-expr/Makefile

## Purpose
Build recipe for ARM pointer metadata and DWARF CFA handling. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 12 lines. Make variables: ASM_SOURCES, C_SOURCES, ASM_OBJS Make targets/rules: ASM_SOURCES, C_SOURCES, ASM_OBJS, %.o.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Darwin/macOS platform behavior.

## Integration Points
Same-directory listed companions: TestArmPointerMetadataCFADwarfExpr.py, main.s. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

# Research: sources/llvm-project/lldb/test/API/macosx/dyld-trie-symbols/Makefile

## Purpose
Build recipe for Mach-O dyld export trie symbol synthesis. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 13 lines. Make variables: OBJCXX_SOURCES, EXE, MAKE_DSYM, LD_EXTRAS, CFLAGS Make targets/rules: OBJCXX_SOURCES, EXE, MAKE_DSYM, all, a.out-stripped YAML top-level keys: all.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Darwin/macOS platform behavior.

## Integration Points
Same-directory listed companions: TestDyldTrieSymbols.py, main.mm. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

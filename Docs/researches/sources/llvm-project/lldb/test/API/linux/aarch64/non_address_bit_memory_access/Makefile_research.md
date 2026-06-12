# Research: sources/llvm-project/lldb/test/API/linux/aarch64/non_address_bit_memory_access/Makefile

## Purpose
Build recipe for AArch64 non-address-bit stripping. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 4 lines. Make variables: C_SOURCES, CFLAGS_EXTRAS Make targets/rules: C_SOURCES, CFLAGS_EXTRAS.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Linux platform behavior; AArch64 target support; MTE-capable kernel/compiler.

## Integration Points
Same-directory listed companions: TestAArch64LinuxNonAddressBitMemoryAccess.py, main.c. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

# Research: sources/llvm-project/clang/lib/Driver/ToolChains/CrossWindows.h

Source group: `group-004902-506fa827bdf3`
Grouped report: `Docs/researches/groups/group-004902-506fa827bdf3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/CrossWindows.h`
- Declares the cross-Windows toolchain surface: `tools::CrossWindows::Assembler`, `tools::CrossWindows::Linker`, and `toolchains::CrossWindowsToolChain`.
- `Assembler` and `Linker` are thin `Tool` subclasses exposing `ConstructJob`; `Linker` also marks itself as a link job and both disable integrated CPP.
- `CrossWindowsToolChain` inherits `Generic_GCC`, signaling that this environment reuses GCC-style search path and linker conventions rather than MSVC-native ones.
- Important declared policy hooks are unwind-table defaults, PIC/PIE defaults, system/C++ include injection, C++ stdlib library injection, supported sanitizers, and tool construction.
- `GetDefaultStackProtectorLevel` is hard-coded to `LangOptions::SSPOff`, which is a significant security-related policy choice exposed directly in the header.
- Integration role: this header is the contract consumed by driver/toolchain selection code; the implementation file fills in the GNU cross-Windows behavior.
- Study note: read this alongside `CrossWindows.cpp` to map each override to the concrete command-line behavior.

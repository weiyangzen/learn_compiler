# Research: sources/llvm-project/clang/lib/Driver/ToolChains/CrossWindows.cpp

Source group: `group-004902-506fa827bdf3`
Grouped report: `Docs/researches/groups/group-004902-506fa827bdf3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/CrossWindows.cpp`
- Implements a GNU-style cross-Windows toolchain: external assembler job construction, linker job construction, and `CrossWindowsToolChain` defaults for PIC, includes, stdlib, and sanitizer support.
- `tools::CrossWindows::Assembler::ConstructJob` is minimal: it picks `--32`/`--64` for x86/x86_64, forwards `-Wa,` and `-Xassembler`, writes `-o`, and invokes `as` from the toolchain path. ARM/AArch64 do not need extra mode flags here.
- `tools::CrossWindows::Linker::ConstructJob` maps the target arch onto GNU ld emulations (`thumb2pe`, `arm64pe`, `i386pe`, `i386pep`), chooses Windows CRT entrypoints, supports `-shared`, `-pie`, `-rdynamic`, `-s`, import library generation, and then composes library inputs via `AddLinkerInputs`, C++ stdlib hooks, runtime libs, and ASan thunks.
- Runtime behavior is explicit: default C runtime is `-lmsvcrt`; `AddRunTimeLibs` is reused for compiler runtime/unwind decisions; ASan on Windows gets special thunk libraries plus an undefined-symbol keepalive for SEH interception.
- Toolchain policy defaults are conservative: unwind tables are only asynchronous on `x86_64`, PIC/PIE/default-forced PIC are only true on `x86_64`, stack protector default is off, and libc++ is the only C++ stdlib library explicitly supported in this file.
- Include path setup uses `SysRoot` directly: `/usr/local/include`, Clang resource includes, `/usr/include`, and libc++ headers at `/usr/include/c++/v1`, with `-nostdinc`/`-nostdincxx` respected.
- Supported sanitizers extend the base toolchain mask with address, pointer-compare, and pointer-subtract.
- Risks: entrypoint naming and linker emulation are arch-specific and partially marked FIXME; the code assumes GNU binutils-style Windows cross tools and does not model MSVC CRT flavor selection (`/MT`/`/MD` TODOs).

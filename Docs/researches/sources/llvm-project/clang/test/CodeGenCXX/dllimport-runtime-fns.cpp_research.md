# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-runtime-fns.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-runtime-fns.cpp`
Purpose: verifies which C++ runtime support functions are marked `dllimport` on different Windows ABIs. MSVC runtime entries like `_CxxThrowException`, `__std_terminate`, and `__RTDynamicCast` stay plain `dso_local`, while Itanium-on-Windows imports `__cxa_throw`, `__cxa_begin_catch`, `_ZSt9terminatev`, and `__dynamic_cast`; MinGW does not.

Important symbols are `foo1`, `foo2`, `foo3`, plus the runtime entry points they trigger. Dependencies are exception-enabled codegen, RTTI/dynamic-cast lowering, and target triple differences (`windows-msvc`, `windows-itanium`, `windows-gnu`). Integration role: locks down ABI-specific runtime declaration attributes, which affects linker behavior and runtime interop. Risk/study note: this is easy to regress when centralizing runtime decl creation because the correct answer differs by C++ ABI, not just by OS.

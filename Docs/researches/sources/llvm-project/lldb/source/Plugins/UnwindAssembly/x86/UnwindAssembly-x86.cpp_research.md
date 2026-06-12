# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/x86/UnwindAssembly-x86.cpp

## Purpose
This file implements the x86 `UnwindAssembly` plugin wrapper. It reads function bytes from the target, initializes `x86AssemblyInspectionEngine`, and delegates detailed pattern analysis to that engine.

## Important APIs and Data Structures
Key methods are `GetNonCallSiteUnwindPlanFromAssembly`, `AugmentUnwindPlanFromCallSite`, `GetFastUnwindPlan`, `FirstNonPrologueInsn`, `CreateInstance`, `Initialize`, and `Terminate`. The class owns a raw `x86AssemblyInspectionEngine *`.

## Control flow
For non-call-site unwinds, the plugin validates the function range, reads function bytes, obtains the thread register context, initializes the engine, and asks it to build a new unwind plan. For call-site augmentation, it first verifies the incoming plan describes a standard initial stack-pointer CFA and PC-at-CFA-minus-wordsize rule; if epilogue coverage is missing, it reads bytes and delegates augmentation to the engine.

`GetFastUnwindPlan` reads the first four opcode bytes and detects classic `push rbp/ebp; mov rsp/esp, rbp/ebp` prologues. If found, it returns the ABI default unwind plan. `FirstNonPrologueInsn` delegates offset detection to the engine and slides the function base address.

## Dependencies
This file depends on `x86AssemblyInspectionEngine`, `PluginManager`, `UnwindPlan`, `ABI`, `Thread`, `RegisterContext`, `RegisterNumber`, `Target`, `Process`, `ArchSpec`, and LLVM target/disassembler support headers.

## Integration points
`LLDB_PLUGIN_DEFINE_ADV` and `PluginManager` register the plugin as `x86`. `CreateInstance` restricts it to `llvm::Triple::x86` and `llvm::Triple::x86_64`. It integrates with process memory reads and ABI default unwind plan creation.

## Risks
`GetFastUnwindPlan` creates a `SmallVector<uint8_t, 4>` but does not resize it before passing `data()` to `ReadMemory`; if the local LLVM container does not provide writable storage for size four without resize, this is fragile. The wrapper assumes full function byte reads; partial memory reads fail analysis. The engine pointer is manually managed.

## Test/Build Signals
Build signals come from `lldbPluginUnwindAssemblyX86`. Runtime tests should cover plugin selection for x86/x86_64 only, standard frame-pointer prologues, epilogue augmentation of eh-frame-like plans, first non-prologue address detection, and failure paths for invalid ranges or unreadable memory.

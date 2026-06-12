# Research: sources/llvm-project/compiler-rt/lib/xray/xray_trampoline_AArch64.S

## Purpose
Provides AArch64 assembly trampolines that bridge compiler-emitted XRay sleds to the runtime handler callbacks.

## Important APIs/Data Structures
- Includes/imports: "../builtins/assembly.h", "../sanitizer_common/sanitizer_asm.h"
- Primary declarations/symbols: ASM_SYMBOL(__xray_FunctionEntry), ASM_SYMBOL(__xray_FunctionEntry), ASM_SYMBOL(__xray_FunctionExit), ASM_SYMBOL(__xray_FunctionExit), ASM_SYMBOL(__xray_FunctionTailExit), ASM_SYMBOL(__xray_FunctionTailExit), ASM_SYMBOL(__xray_ArgLoggerEntry), ASM_SYMBOL(__xray_ArgLoggerEntry), ASM_SYMBOL(__xray_CustomEvent), ASM_SYMBOL(__xray_CustomEvent) (12 total)
- Exported __xray_* labels are the ABI surface consumed by compiler-emitted sled calls/jumps.
- The assembly depends on sanitizer_common assembly macros and mangled __xray handler globals such as XRayPatchedFunction where present.

## Control Flow
- Control enters through exported XRay trampoline labels, saves the architecture-required volatile state, dispatches to the active runtime handler when present, restores state, and returns to the instrumented program.
- Trampoline entry labels in this file include: ASM_SYMBOL(__xray_FunctionEntry), ASM_SYMBOL(__xray_FunctionEntry), ASM_SYMBOL(__xray_FunctionExit), ASM_SYMBOL(__xray_FunctionExit), ASM_SYMBOL(__xray_FunctionTailExit), ASM_SYMBOL(__xray_FunctionTailExit), ASM_SYMBOL(__xray_ArgLoggerEntry), ASM_SYMBOL(__xray_ArgLoggerEntry) (12 symbol references found).
- Typical flow saves registers/return state, loads the active handler pointer, skips the call if no handler is installed, passes function id and entry type, then restores state.
- Custom and typed event trampolines, when present, forward event arguments to the corresponding patched event handler.

## Dependencies
- Direct includes/imports: "../builtins/assembly.h", "../sanitizer_common/sanitizer_asm.h"
- Depends on XRay runtime globals, sanitizer_common support, target ABI conventions, and compiler-emitted sled layouts.
- Assembly files are target-specific and integrate with builtins/sanitizer assembly macro headers where included.

## Integration Points
- Integrated into compiler-rt XRay runtime builds for supported targets.
- Called from compiler-inserted instrumentation sleds or from XRay runtime components that manage logging, timing, or patching.
- The exported trampoline labels are referenced by XRayTrampolines and by patching code that rewrites sleds to call or jump to them.

## Risks
- Register save/restore order, stack alignment, and ABI-specific call-clobber rules are the highest-risk areas.
- Handler pointers may be null or patched concurrently, so trampoline loads and conditional branches must preserve runtime safety.
- Small instruction-sequence changes can break patch-size assumptions made by compiler-emitted XRay sleds.

## Test/Build Signals
- Build signal is successful assembly for the target architecture and linkage of the exported XRay trampoline symbols.

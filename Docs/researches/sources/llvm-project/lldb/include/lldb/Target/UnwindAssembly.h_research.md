# Research: sources/llvm-project/lldb/include/lldb/Target/UnwindAssembly.h

## Purpose

`UnwindAssembly.h` declares a plug-in interface for deriving or augmenting unwind plans from machine instructions for a specific architecture.

## Important APIs and Data Structures

- `UnwindAssembly` derives from `PluginInterface` and `enable_shared_from_this`.
- `FindPlugin()` selects an implementation for an `ArchSpec`.
- Virtual APIs include `GetNonCallSiteUnwindPlanFromAssembly()`, `AugmentUnwindPlanFromCallSite()`, `GetFastUnwindPlan()`, and `FirstNonPrologueInsn()`.
- The base stores the architecture in `m_arch`.

## Control Flow

When symbolic unwind data is insufficient or needs augmentation, LLDB finds an architecture-specific assembly unwinder. The plug-in analyzes function address ranges in an execution context, fills or augments an `UnwindPlan`, and can identify the first non-prologue instruction.

## Dependencies

The header depends on `PluginInterface`, `ArchSpec`, `AddressRange`, `Thread`, `UnwindPlan`, `ExecutionContext`, and `Address`.

## Integration Points

It connects architecture plug-ins, stack unwinding, prologue analysis, and fast unwind-plan creation. It can be used before process launch when only a target execution context is available.

## Risks

Assembly-derived unwind plans are architecture-specific and can be wrong for hand-written assembly, epilogues, or optimized prologues. The `thread` may be absent for pre-launch analysis, so implementations must handle limited context.

## Test/Build Signals

Signals include plug-in selection per architecture, valid unwind plans for call and non-call sites, fast unwind plan correctness, and accurate first-non-prologue instruction detection.

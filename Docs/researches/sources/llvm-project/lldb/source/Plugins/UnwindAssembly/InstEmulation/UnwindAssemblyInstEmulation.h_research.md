# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/InstEmulation/UnwindAssemblyInstEmulation.h

## Purpose
This header declares the `UnwindAssemblyInstEmulation` plugin class. The class adapts an `EmulateInstruction` backend into LLDB's `UnwindAssembly` interface.

## Important APIs and Data Structures
The public API overrides `GetNonCallSiteUnwindPlanFromAssembly`, `AugmentUnwindPlanFromCallSite`, `GetFastUnwindPlan`, and `FirstNonPrologueInsn`. It also exposes static plugin lifecycle methods and `CreateInstance`. Private callback methods provide emulator memory/register access.

The main data structure is `UnwindState`, containing the current unwind row, CFA register info, frame-pointer-as-CFA flag, and synthetic register values. `m_pushed_regs` maps unwind register numbers to synthetic stack addresses.

## Control flow
Instances are created through `CreateInstance`, not directly. The private constructor stores the emulator, installs callbacks, and initializes a synthetic CFA high address based on address size. During analysis, the implementation updates `m_state` and marks `m_curr_row_modified` when callbacks change the current unwind row.

## Dependencies
The header depends on `EmulateInstruction`, `UnwindPlan`, `UnwindAssembly`, `RegisterValue`, and LLDB private forward declarations. It also uses STL maps and smart pointers through included LLDB headers.

## Integration points
The class plugs into `PluginManager` under the name `inst-emulation` and into architecture-specific instruction emulation through `EmulateInstruction` callbacks. It participates in LLDB unwinding through the `UnwindAssembly` virtual interface.

## Risks
The class stores raw pointers to the active `AddressRange` and `UnwindPlan` during analysis, so those must outlive a running analysis call. Callback behavior depends on correct baton setup. Synthetic CFA address arithmetic assumes address-byte-size-derived high-bit values fit the selected architecture.

## Test/Build Signals
Build coverage comes from compiling the plugin target and its header users. Runtime tests should verify callback installation, plugin creation only when an emulator exists, and stable unwind row output for stack pushes, frame-pointer setup, stack adjustment, branch, and pop sequences.

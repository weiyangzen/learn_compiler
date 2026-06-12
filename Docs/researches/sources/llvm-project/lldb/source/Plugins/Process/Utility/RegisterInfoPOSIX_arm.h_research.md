# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_arm.h

## Purpose
This header declares the POSIX ARM register-info provider. It describes ARM GPR, FPU/NEON, exception, TLS, and debug register layouts and exposes register sets through `RegisterInfoAndSetInterface`.

## Important APIs/data structures
`RegisterInfoPOSIX_arm` defines register-set indices `GPRegSet`, `FPRegSet`, and `TLSRegSet`. Layout structs include `GPR` with r0-r15 and cpsr, `FPU` with overlapping s/d/q NEON views and fpscr, `EXC`, `TLS`, and `DBG` breakpoint/watchpoint arrays. Public methods return GPR/FPR sizes, register info, register counts, set counts, set pointers, and set membership.

## Control flow
The constructor selects the architecture-specific static table and records whether the TLS register should be user-visible. Query methods then return static sizes/tables or TLS-aware set counts.

## Dependencies
It depends on `RegisterInfoAndSetInterface.h`, `lldb/Target/RegisterContext.h`, and LLDB private headers.

## Integration points
Native Linux ARM register contexts use this class to expose register sets and to decide whether `tpidruro` should be included. The implementation includes `RegisterInfos_arm.h` for the actual `RegisterInfo` table.

## Risks
The optional TLS set is only safe for users that know how to read it. Mismatches between these layout structs and offset macros in the `.cpp` would corrupt register offsets. Overlapping FPU representations require accurate invalidation metadata in `RegisterInfos_arm.h`.

## Test/build signals
Build coverage should compile the header with the ARM register-info table. Runtime tests should verify TLS-on/TLS-off set counts, ARM GPR/FPU sizes, and set membership for GPR, FPU, and `tpidruro`.

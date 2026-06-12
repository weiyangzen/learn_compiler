# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_loongarch64.h

## Purpose
Declares the shared POSIX LoongArch64 register context base.

## Important APIs/data structures
The class owns `RegisterInfoPOSIX_loongarch64`, declares metadata APIs, register classification helpers for GPR/FPR/LSX/LASX, FPR size and FCSR register-number helpers, and read/write hooks.

## Control flow
The template-method design lets subclasses implement register transfer while the base manages metadata and classification. LSX/LASX read/write hooks default to false.

## Dependencies
Depends on `RegisterInfoInterface`, `RegisterInfoPOSIX_loongarch64`, LoongArch register enums, LLDB `RegisterContext`, and logging declarations.

## Integration points
Used by POSIX LoongArch64 process plugins.

## Risks
Optional vector register support requires subclass overrides. If register-info feature sets change, helper classifications and FCSR numbering must remain aligned.

## Test/build signals
Build signals are successful subclassing and correct enum availability for LoongArch register numbers.

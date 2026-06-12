# Research: sources/llvm-project/lldb/source/Plugins/ABI/LoongArch/ABISysV_loongarch.h

## Purpose
Declares the LoongArch SysV ABI plugin class used by LLDB for LoongArch32 and LoongArch64 process ABI behavior.

## Important APIs/data structures
`ABISysV_loongarch` derives from `RegInfoBasedABI`. It declares call setup, argument reading, return-value setting/extraction, unwind plans, volatility checks, register-info exposure, and dynamic register-info augmentation. It stores `bool m_is_la64` and exposes `SetIsLA64`.

## Control flow
Inline CFA validation requires 16-byte alignment. Code-address validation requires 4-byte alignment. The constructor is private through inherited-constructor hiding, so `CreateInstance` sets architecture width before returning the ABI object.

## Dependencies
The header depends on LLVM triple parsing, LLDB ABI/process/flags headers, and private LLDB declarations. It references dynamic register info, thread/value/frame/register/unwind/process/architecture types.

## Integration points
The plugin name is `sysv-loongarch`. `AugmentRegisterInfo` lets the implementation add ABI aliases and generic register numbers after process register discovery. The class is compiled by the LoongArch ABI plugin target.

## Risks
The `m_is_la64` field has no default initializer in the header, so correctness depends on `CreateInstance` calling `SetIsLA64` before use. CFA validation rejects zero implicitly only if zero is considered aligned, so additional validity checks may be needed elsewhere.

## Test/build signals
Compilation checks the ABI override surface. Runtime tests should verify LA32 vs LA64 setup, 16-byte CFA alignment behavior, 4-byte PC validation, and alias augmentation for `a0`-`a7`, `ra`, `sp`, and `fp`.

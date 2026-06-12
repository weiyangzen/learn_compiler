# Research: sources/llvm-project/lldb/source/Plugins/ABI/AArch64/ABISysV_arm64.h

## Purpose
Declares the SysV AArch64 ABI plugin interface used by LLDB for non-Apple ARM64 targets. The header defines the class contract that the implementation supplies for calls, arguments, return values, address normalization, register volatility, and memory permission overlays.

## Important APIs/data structures
`ABISysV_arm64` inherits from `ABIAArch64`. It overrides ABI hooks for red-zone size, trivial calls, argument extraction, return-value setting, return-value extraction, register volatility, CFA and code-address validation, pointer return register selection, code/data address fixing, and memory permissions. It exposes static plugin lifecycle methods `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`.

## Control flow
The class is constructed only through `CreateInstance`; the base constructor is hidden in `private` with `using ABIAArch64::ABIAArch64`. Inline validation keeps CFA values nonzero and 8-byte aligned, while code addresses must be 4-byte aligned. `FixCodeAddress`, `FixDataAddress`, and `GetMemoryPermissions` are declared here and implemented in the source file for process-specific Linux behavior.

## Dependencies
The header depends on `Plugins/ABI/AArch64/ABIAArch64.h` and LLDB private declarations. It uses `lldb::addr_t`, `lldb::ABISP`, `lldb::ProcessSP`, `lldb::StackFrameSP`, `lldb::ValueObjectSP`, `lldb_private::Thread`, `ValueList`, `RegisterInfo`, `RegisterContext`, `Status`, and `ArchSpec`.

## Integration points
The class plugs into LLDB's ABI plugin manager under the static name `SysV-arm64`. It is included by the AArch64 ABI CMake target and is expected by the corresponding `.cpp` implementation. The virtual methods connect to expression evaluation, unwinding heuristics, register-save analysis, process address masks, and memory-region permission checks.

## Risks
The relaxed CFA alignment intentionally accepts 8-byte alignment despite the architectural 16-byte frame convention, which trades strictness for better trap-handler unwinding. Code-address validation only enforces 4-byte alignment and does not check mapped/executable memory. The header declares memory overlay behavior but correctness depends on target register availability.

## Test/build signals
Successful compilation confirms the override signatures match `ABIAArch64` and `ABI`. Runtime signals are plugin registration as `SysV-arm64`, correct ABI selection for non-Apple AArch64 triples, and tests that hit the inline CFA/code-address validators.

# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARM/ABISysV_arm.h

## Purpose
Declares the non-Apple SysV 32-bit ARM ABI plugin class used by LLDB for ARM and Thumb targets.

## Important APIs/data structures
`ABISysV_arm` derives from `RegInfoBasedABI` and declares overrides for red-zone size, trivial-call setup, argument reading, return-value setting/extraction, unwind plans, register volatility, register-info exposure, and address validation. It adds `IsArmHardFloat` to branch behavior based on the target ABI flags.

## Control flow
Inline CFA validation requires nonzero 4-byte alignment. Code-address validation only requires the address to fit in 32 bits because Thumb function pointers may carry mode information in bit zero. `FixCodeAddress` clears bit zero after mode has been interpreted elsewhere. Construction is private outside `CreateInstance`.

## Dependencies
The header depends on `lldb/Target/ABI.h` and LLDB private declarations. It references LLDB thread, value, frame, process, architecture, register, unwind, and value-object types.

## Integration points
The static plugin name is `SysV-arm`. The class is built into `lldbPluginABIARM` and registered by the ARM aggregator. `GetRegisterInfoArray` connects the implementation's register table to `RegInfoBasedABI`.

## Risks
Inline validation allows any 32-bit code address, so invalid memory is caught later. ABI behavior is sensitive to `IsArmHardFloat`; incorrect architecture flags would decode returns using the wrong register class.

## Test/build signals
Compile signals validate the override surface. Runtime tests should cover ABI selection for non-Apple ARM/Thumb, code-address bit stripping, CFA validation, and hard-float flag-dependent return paths.

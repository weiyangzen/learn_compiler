# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/RegisterContextMinidump_x86_64.cpp

## Purpose
Converts a 64-bit x86_64 minidump CONTEXT record into the GPR layout expected by LLDB's existing Linux/POSIX x86_64 core register context.

## Important APIs/data structures
- `ConvertMinidumpContext_x86_64` maps minidump register fields into a `DataBufferHeap` sized by `RegisterInfoInterface::GetGPRSize()`.
- `getDestRegister` sizes destination copies for 16-bit segment registers, 32-bit flags, and 64-bit GPRs.
- `writeBaseRegister` handles LLDB-specific FS/GS base fields without truncation.

## Control flow
The converter rejects truncated input and contexts missing the x86_64 flag. It copies control registers, segment registers, integer registers, and LLDB-specific FS/GS base values when corresponding context flags are set. Floating-point/vector state is not converted.

## Dependencies
Depends on `RegisterContextMinidump_x86_64.h`, LLDB `DataBufferHeap`, x86 register enums, and Process Utility register-info layouts.

## Integration points
`ThreadMinidump` uses this converter with `RegisterContextLinux_x86_64`, then wraps the converted data in `RegisterContextCorePOSIX_x86`. LLDB-generated minidumps can include `LLDBSpecific` FS/GS base values consumed here.

## Risks
A TODO notes register enum/layout issues around base registers; `writeBaseRegister` is a targeted workaround. Floating-point registers are omitted. Missing flag groups leave zeroed destination registers. Segment and flags truncation must stay aligned with destination register definitions.

## Test/build signals
Built by the minidump plugin. Tests should cover x86_64 control/integer/segment groups, LLDB-specific FS/GS base fields, truncated input, wrong architecture flags, and expected null returns.

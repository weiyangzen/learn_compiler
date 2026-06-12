# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/RegisterContextMinidump_ARM64.h

## Purpose
Declares the ARM64 minidump register context and raw context layout.

## Important APIs/data structures
- `RegisterContextMinidump_ARM64 : RegisterContext` provides immutable register metadata and reads.
- `Context` contains `context_flags`, 32 X registers, PC, CPSR, FPSR, FPCR, and 32 128-bit vector registers.
- `Flags` identifies ARM64 integer and floating-point context groups.

## Control flow
The object is constructed from minidump context bytes and then acts as an always-valid, read-only register context. Register invalidation is intentionally a no-op.

## Dependencies
Depends on `MinidumpTypes.h`, LLDB `RegisterContext`, register-info interfaces, LLVM ArrayRef and bitmask utilities.

## Integration points
Created by `ThreadMinidump` for `aarch64` minidumps. The register info table supports LLDB register display, generic register lookup, and unwinding.

## Risks
The raw layout must match minidump producer conventions. Future ARM64 context extensions or validity-flag handling would need careful integration to avoid exposing bogus zero registers.

## Test/build signals
Validated by minidump plugin compilation and architecture-specific register-context tests over known ARM64 context data.

# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextRegisterInfo.h

## Purpose
`NativeRegisterContextRegisterInfo.h` declares a native register-context base that sources register metadata from a `RegisterInfoInterface`.

## Important APIs/data structures
`NativeRegisterContextRegisterInfo` derives from `NativeRegisterContext`, stores `const RegisterInfoInterface *m_register_info_interface`, and overrides register-count and register-info queries.

## Control flow
Concrete native register contexts inherit this class to reuse metadata forwarding while implementing actual register read/write behavior elsewhere.

## Dependencies
It depends on `lldb/Host/common/NativeRegisterContext.h` and forward-declared `RegisterInfoInterface`.

## Integration points
Architecture-specific native register contexts and debug-register helpers use this class as their common metadata base.

## Risks
The pointer is not owned by this class, so lifetime must be managed by the concrete context or process plugin.

## Test/build signals
Build coverage includes all native register contexts that derive from it. Tests should ensure register counts and metadata remain valid after context construction.

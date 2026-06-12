# Research: sources/llvm-project/lldb/source/Plugins/ABI/SystemZ/ABISysV_s390x.h

## Purpose
Declares the LLDB ABI plugin class for s390x System V targets. It defines the ABI hook surface and s390x-specific frame/code validation and fallback register-location APIs.

## Important APIs/data structures
- `class ABISysV_s390x : public lldb_private::RegInfoBasedABI`.
- Overrides include call preparation, argument retrieval, return handling, unwind creation, fallback register locations, volatility, red-zone size, and register info access.
- `GetFallbackRegisterLocation` is declared to customize unwinding when register locations are missing.
- Static plugin APIs expose initialization, termination, instance creation, and plugin name `sysv-s390x`.

## Control flow
LLDB constructs this class through `CreateInstance` and dispatches ABI operations through virtual methods. Inline `CallFrameAddressIsValid` rejects zero and non-8-byte-aligned CFAs. Inline `CodeAddressIsValid` requires even addresses because s390x code addresses must be 2-byte aligned.

## Dependencies
Includes `lldb/Target/ABI.h` and `lldb/lldb-private.h`. It references LLDB process, arch, thread, value, unwind, status, and register types through declarations and overrides.

## Integration points
Implemented by `ABISysV_s390x.cpp` and built into `lldbPluginABISystemZ`. The fallback register-location hook integrates with LLDB unwind behavior, and register metadata integrates through `RegInfoBasedABI`.

## Risks
CFA and PC validation are simple predicates; they do not verify mapped memory or actual code. Relaxing or tightening these checks affects unwinding and stepping behavior across all s390x targets. The declared `CreateRegisterMapIfNeeded` helper is not behaviorally visible in the header and should be reviewed before refactoring.

## Test/build signals
Compile-time signals include override compatibility. Runtime signals should cover plugin selection for `systemz`, CFA zero/alignment rejection, odd-PC rejection, fallback register-location behavior, and call/return/unwind hook invocation.

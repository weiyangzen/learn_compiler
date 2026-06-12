# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextFreeBSD_powerpc.h

## Purpose
Declares FreeBSD PowerPC register-info providers for common base, 32-bit, and 64-bit modes.

## Important APIs/data structures
Classes are `RegisterContextFreeBSD_powerpc`, `RegisterContextFreeBSD_powerpc32`, and `RegisterContextFreeBSD_powerpc64`, all deriving directly or indirectly from `RegisterInfoInterface` and overriding GPR size, register info, and register count.

## Control flow
The declarations split shared target-architecture storage from concrete 32/64-bit metadata selection implemented in the `.cpp` file.

## Dependencies
Depends on `RegisterInfoInterface.h`.

## Integration points
Used by POSIX PowerPC register contexts for FreeBSD-specific register layouts.

## Risks
The base class is declared concrete but functions as abstract by behavior, so callers must choose the 32-bit or 64-bit subclass explicitly.

## Test/build signals
Build signals are override compatibility and successful inclusion by FreeBSD PowerPC process code.

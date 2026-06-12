# Research: sources/linux/include/linux/cc_platform.h

## Purpose
Declares a generic interface for querying and setting active confidential-computing platform attributes.

## Important APIs/Data Structures
`enum cc_attr` enumerates memory encryption, host/guest encryption, encrypted guest state, string I/O unrolling, SEV-SNP guest/host features, secure TSC, and secure AVIC attributes. APIs are `cc_platform_has()`, `cc_platform_set()`, and `cc_platform_clear()`.

## Control Flow
When `CONFIG_ARCH_HAS_CC_PLATFORM` is enabled, architecture code implements the APIs. Otherwise inline stubs report no attributes and ignore set/clear operations.

## Dependencies
Includes types and stddef headers.

## Integration Points
Used by architecture-independent code that must adapt behavior under SME, SEV, SEV-ES, SEV-SNP, TDX-like I/O constraints, or related protected guest/host modes.

## Risks
Disabled stubs can hide needed behavior on architectures that fail to implement the config. Attribute names represent active state, not merely hardware support.

## Test/Build Signals
Tests should cover architecture attribute reporting, set/clear behavior where supported, and fallback behavior on non-confidential-computing builds.

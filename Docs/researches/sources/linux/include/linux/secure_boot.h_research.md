# Research: sources/linux/include/linux/secure_boot.h

## Purpose
This header provides an architecture hook for querying whether platform secure boot is enabled.

## Important APIs/Data Structures
The only public API is `arch_get_secureboot()`. When `CONFIG_HAVE_ARCH_GET_SECUREBOOT` is set, it is declared as an architecture-provided function returning `bool`; otherwise an inline stub returns `false`.

## Control Flow
Security or platform code calls `arch_get_secureboot()` when it needs a secure-boot state. The call either dispatches to architecture-specific logic or returns `false` on unsupported builds.

## Dependencies
The file includes `linux/types.h` for `bool`. It is gated by `CONFIG_HAVE_ARCH_GET_SECUREBOOT`.

## Integration Points
It integrates architecture firmware/boot-state detection with generic security policy, lockdown, integrity, or platform reporting code that may vary behavior when secure boot is active.

## Risks
Unsupported architectures are indistinguishable from disabled secure boot because the fallback returns `false`. Callers that need to distinguish "not supported" from "disabled" cannot do so through this API.

## Test/Build Signals
Build signals include successful compilation both with and without an architecture implementation. Runtime signals are architecture-specific secure-boot detection values and policy decisions that consume this state.

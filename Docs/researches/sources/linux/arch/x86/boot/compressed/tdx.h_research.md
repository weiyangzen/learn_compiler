# Research: sources/linux/arch/x86/boot/compressed/tdx.h

## Purpose
Defines the tiny configuration-gated interface for early TDX detection in the compressed kernel.

## Important APIs/Data Structures
- `early_tdx_detect` is declared when `CONFIG_INTEL_TDX_GUEST` is enabled and replaced with an empty inline stub otherwise.

## Control Flow
There is no runtime control flow here; the header simply lets early boot callers invoke `early_tdx_detect()` unconditionally while the preprocessor chooses the real function or the no-op.

## Dependencies
Depends only on `linux/types.h` for basic integer types. The real implementation lives in `tdx.c`.

## Integration Points
Included from `misc.h`, which makes TDX detection part of the general compressed-boot environment alongside SEV and EFI hooks.

## Risks
Minimal surface means there is little room for misuse, but it also hides whether a build actually compiled in TDX support unless the caller inspects configuration. The stub path can make missing TDX support look like a benign non-TDX environment.

## Test/Build Signals
Build signal is correct preprocessing under both TDX-enabled and disabled configurations. Runtime signal is simply whether `misc.c` can call the helper without conditional code.

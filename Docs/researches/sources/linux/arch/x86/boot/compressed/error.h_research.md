# Research: sources/linux/arch/x86/boot/compressed/error.h

## Purpose
This header publishes the compressed boot error-reporting API and annotates fatal entry points with compiler attributes.

## Important APIs/Data Structures
- Function declarations: `warn()`, `error()`, and `panic()`.
- Attributes: `error()` is `__noreturn`; `panic()` is `__noreturn __cold`.

## Control Flow
- The header itself has no runtime flow. Its job is to make callers aware that `error()` and `panic()` do not return so the compiler can optimize/control flow correctly.

## Dependencies
- Depends on `<linux/compiler.h>` for attribute macros.
- Implementations live in `error.c`.

## Integration Points
- Included by compressed boot sources that need diagnostics or fatal shutdown.
- The attributes affect caller code generation and warning quality across the decompressor.

## Risks
- If declarations drift from implementation semantics, callers may get incorrect optimization assumptions.
- The `panic()` declaration is unconditional while the implementation is `CONFIG_EFI_STUB`-guarded, so linkage expectations depend on broader build composition.

## Test/Build Signals
- Successful inclusion and correct no-return control-flow behavior in callers are the relevant signals.
- Link-time success under EFI-stub and non-EFI-stub configurations validates that the declaration/implementation split is still coherent.

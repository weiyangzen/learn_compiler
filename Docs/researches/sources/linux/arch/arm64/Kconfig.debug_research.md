# Research: sources/linux/arch/arm64/Kconfig.debug

## Purpose
This file adds a small set of arm64-specific debugging and test configuration options beyond the main arm64 Kconfig.

## Important APIs/data structures
- `config PID_IN_CONTEXTIDR`: writes the current PID into `CONTEXTIDR` for hardware tracing use.
- `config DEBUG_EFI`: enables extra EFI debugging when both `EFI` and `DEBUG_INFO` are present.
- `config ARM64_RELOC_TEST`: relocation testing module, `tristate`, dependent on `m`.
- `source "drivers/hwtracing/coresight/Kconfig"`: pulls in CoreSight tracing options from this debug menu context.

## Control flow
- Kconfig exposes three arm64-specific debug/test toggles with narrow dependencies.
- It then includes CoreSight hardware tracing options, which pair naturally with `PID_IN_CONTEXTIDR`.

## Dependencies
- `DEBUG_EFI` depends on `EFI && DEBUG_INFO`.
- `ARM64_RELOC_TEST` depends on modular builds.
- CoreSight options depend on the imported tracing menu definitions.

## Integration points
- Extends the arm64 configuration experience for developers investigating firmware, relocation, or hardware trace behavior.
- Hooks directly into the generic CoreSight tracing Kconfig.

## Risks
- Debug options add overhead or debug-only behavior, especially PID writes on context switch.
- `ARM64_RELOC_TEST` is test-only and should not be confused with production functionality.

## Test/build signals
- Build signals are conditional visibility and successful compilation of the relocation test module when enabled.
- Runtime signals include visible PID tagging in hardware trace and expanded EFI diagnostics.

# Research: sources/linux/drivers/firmware/efi/libstub/x86-stub.h

## Purpose

This header declares x86 EFI stub helpers shared between the main x86 stub and 5-level paging code.

## Important APIs/Data Structures

- `efi_adjust_memory_range_protection()` changes firmware memory attributes for a physical range.
- When `CONFIG_X86_5LEVEL` is enabled, `efi_setup_5level_paging()` and `efi_5level_switch()` are declared.
- Inline no-op fallbacks return success/do nothing when 5-level paging support is not built.

## Control Flow

There is no runtime flow. Compile-time configuration chooses real LA57 transition helpers or stubbed versions so callers in `x86-stub.c` can be unconditional.

## Dependencies

It depends on `<linux/efi.h>` for `efi_status_t`.

## Integration Points

`x86-stub.c` includes this header to call memory-protection and LA57 helpers. `x86-5lvl.c` includes it for consistent prototypes.

## Risks

Prototype mismatch or incorrect fallbacks would either break builds or silently skip required paging preparation. The no-op 5-level behavior is only correct when the feature is not configured.

## Test/Build Signals

Build signals include x86 EFI builds with `CONFIG_X86_5LEVEL=y` and `n`. Runtime behavior is validated through the corresponding `x86-5lvl.c` switch path or absence of that path.

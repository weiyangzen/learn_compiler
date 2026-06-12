# Research: sources/linux/arch/powerpc/include/asm/dcr.h

## Purpose
Presents the architecture-level DCR API by aliasing the native DCR implementation and exposing device-tree resource helpers.

## Important APIs/data structures
When `CONFIG_PPC_DCR` is enabled, `dcr_host_t` is typedefed to `dcr_host_native_t`, and macros such as `dcr_map`, `dcr_unmap`, `dcr_read`, and `dcr_write` forward to the native helpers. The file also declares `dcr_resource_start()` and `dcr_resource_len()`.

## Control flow
There is no local execution path beyond preprocessor selection. Callers include this header and use the generic `dcr_*` names, which either exist or disappear with `CONFIG_PPC_DCR`.

## Dependencies
Depends on `asm/dcr-native.h` and is gated by `__KERNEL__`, `!__ASSEMBLER__`, and `CONFIG_PPC_DCR`.

## Integration points
This is the stable front door for DCR-capable platform code and drivers that do not want to bind directly to the native implementation.

## Risks
Because the API is config-gated, code must handle builds where `CONFIG_PPC_DCR` is absent. Resource helpers also rely on the device tree accurately describing DCR windows.

## Test/build signals
Build signals are successful driver compilation in DCR-enabled configurations. Runtime confidence comes from correct DCR mapping/resource discovery on relevant embedded platforms.

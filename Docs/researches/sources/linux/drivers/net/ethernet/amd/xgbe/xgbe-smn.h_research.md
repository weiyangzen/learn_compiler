# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-smn.h

## Purpose
This header abstracts AMD System Management Network access for the XGBE PCI driver. It either includes the real AMD northbridge SMN helpers or provides local stubs that fail cleanly when SMN support is not configured.

## Important APIs and Data Structures
- `amd_smn_write(u16 node, u32 address, u32 value)` writes an SMN register when `CONFIG_AMD_NB` is enabled.
- `amd_smn_read(u16 node, u32 address, u32 *value)` reads an SMN register when `CONFIG_AMD_NB` is enabled.
- When `CONFIG_AMD_NB` is disabled, inline fallback functions return `-ENODEV`.
- The include guard is `__SMN_H__`.

## Control Flow
The header is compile-time conditional. With `CONFIG_AMD_NB`, it includes `<asm/amd/nb.h>` and uses the platform-provided functions. Without that config, it defines inline functions with the same signatures that return failure. There is no runtime branching inside the header.

## Dependencies
The real implementation depends on the architecture AMD northbridge header. The fallback path only depends on standard integer and error-code definitions already available to including code.

## Integration Points
- `xgbe-pci.c` includes this header and calls `amd_smn_read()` to fetch v3 XPCS window definition data through SMN when `pdata->vdata->xpcs_access == XGBE_XPCS_ACCESS_V3`.
- Probe error handling in `xgbe-pci.c` treats SMN read failure as a PCI probe failure for v3 devices.

## Risks
If a build targets hardware requiring SMN-based XPCS access but lacks `CONFIG_AMD_NB`, probe will fail with `-ENODEV`. The fallback stubs are useful for compilation but not functional for v3 hardware paths. Any signature mismatch with `<asm/amd/nb.h>` would break builds because this header intentionally mirrors those helper names.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_AMD_NB` enabled and disabled. Runtime validation on v3 PCI hardware should confirm `amd_smn_read()` succeeds during XPCS window setup; disabled-SMN builds should fail probe clearly instead of dereferencing invalid data.

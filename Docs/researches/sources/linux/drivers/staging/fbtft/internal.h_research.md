# Research: sources/linux/drivers/staging/fbtft/internal.h

## Purpose
`internal.h` is the small private header that connects FBTFT core code to its sysfs/gamma helper implementation without exposing those helpers as part of the broader panel-driver-facing API.

## Important APIs/data structures
- Declares `fbtft_sysfs_init()` and `fbtft_sysfs_exit()` for lifecycle integration.
- Declares `fbtft_expand_debug_value()` for debug mask normalization.
- Declares `fbtft_gamma_parse_str()` for parsing gamma curve strings into `u32` arrays.
- Relies on `struct fbtft_par` being defined by the including translation unit through `fbtft.h`.

## Control flow
`fbtft-core.c` includes this header and calls the sysfs helpers during framebuffer register/unregister, debug expansion while allocating framebuffer data, and gamma parsing while preparing initial curves. `fbtft-sysfs.c` provides the implementations.

## Dependencies
The header has include guards only and intentionally does not include `fbtft.h` itself. It depends on callers including the public FBTFT definitions first.

## Integration points
The file marks the boundary between core allocation/registration logic and sysfs-specific logic. It avoids placing sysfs helper declarations in `fbtft.h`, which is consumed by panel drivers.

## Risks
Because this header assumes prior type declarations, include-order mistakes would produce compile errors. The private boundary is conventional only; any file including it can call the helpers.

## Test/build signals
Build success of `fbtft-core.c` and `fbtft-sysfs.c` confirms the prototypes match implementations. Runtime signals are indirect through created sysfs files and parsed debug/gamma settings.

# Research: sources/libtool/libltdl/loaders/dyld.c

## Purpose
This file implements libltdl’s Darwin/macOS loader backend using the older dyld/NSModule APIs and compatibility shims around Mach-O image handling.

## Important APIs/data structures
- Exported loader entry point `dyld_LTX_get_vtable`.
- Loader callbacks `vl_init`, `vl_exit`, `vm_open`, `vm_close`, and `vm_sym`.
- Static function pointers discovered at runtime via `_dyld_func_lookup`: `lt__addimage`, `lt__image_symbol`, `lt__image_symbol_p`, `lt__module_export`.
- Helper functions: `dylderror`, `lt__nsmodule_get_header`, `lt__header_get_instnam`, `lt__match_loadedlib`, `lt__linkedlib_symbol`.
- Global `dyld_cannot_close` stores a pre-registered libltdl error code for non-closeable dylibs.

## Control flow
`get_vtable` lazily allocates the singleton vtable, configuring symbol prefix `_` and an explicit `dlloader_init` hook. `vl_init` verifies dyld availability, resolves optional helper entry points from the loader, and registers an error string for the unsupported “close a dylib” case. `vm_open` returns `(lt_module)-1` for the main program when no filename is passed. Otherwise it first tries `NSCreateObjectFileImageFromFile` plus `NSLinkModule` for bundle-style modules, exporting them with `NSMakePrivateModulePublic`; if the file is an inappropriate object-file image but image lookup helpers exist, it falls back to `NSAddImage`. `vm_close` distinguishes image handles from module handles by inspecting the Mach-O header magic, refusing to unload dylib images and applying special `NSUnLinkModule` flags for modules with static destructors or PPC lazy references. `vm_sym` resolves symbols either from the main program, directly from the image/module, or by scanning linked dependent dylibs for the symbol as a fallback.

## Dependencies
- Internal headers `lt__private.h`, `lt_dlloader.h`, and `lt__strl.h` transitively.
- Mach-O headers such as `<mach-o/dyld.h>` and `<mach-o/getsect.h>`.
- Numerous dyld C APIs including `NSCreateObjectFileImageFromFile`, `NSLinkModule`, `NSLookupSymbolInModule`, `_dyld_lookup_and_bind`, and image iteration helpers.

## Integration points
- Implements the shared `lt_dlvtable` backend contract.
- Relies on libltdl error helpers and string portability wrappers.
- Handles both module-style bundles and already-loaded/shared-image cases needed by libltdl on Darwin.

## Risks
- This backend targets older dyld APIs and contains several compatibility defines, which suggests higher maintenance risk on modern Darwin toolchains.
- Handle-type discrimination via Mach-O magic and special-case sentinel `(lt_module)-1` is subtle and easy to misuse.
- The code explicitly avoids unloading certain modules because of destructor-related crashes, indicating known platform fragility.

## Test/build signals
- Successful `vl_init` requires dyld presence and symbol lookup support.
- Runtime open/close/symbol failures map to libltdl errors, including a custom “can’t close a dylib” path.
- macOS-specific compilation is gated by Mach-O header availability macros.

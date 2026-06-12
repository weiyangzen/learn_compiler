# Research: sources/linux/scripts/Makefile.propeller

## Purpose
`Makefile.propeller` defines Clang Propeller optimization flags for profile-guided basic-block/function layout.

## Important APIs/data structures
It exports `CFLAGS_PROPELLER_CLANG` and appends to `KBUILD_LDFLAGS` based on `CLANG_PROPELLER_PROFILE_PREFIX` and `CONFIG_LTO_CLANG_THIN`.

## Control flow
When a profile prefix is supplied, it adds `-fbasic-block-sections=list=..._cc_profile.txt` and function-section flags to compilation, plus linker `--symbol-ordering-file` and `--propeller-optimize` inputs. For ThinLTO it adds plugin options and `--lto-basic-block-sections`.

## Dependencies
It depends on Clang/LLD Propeller support and profile files named from `CLANG_PROPELLER_PROFILE_PREFIX`.

## Integration points
`Makefile.lib` applies exported Propeller C flags to selected objects when Propeller is configured.

## Risks
Missing or stale profile files can break or degrade builds. Propeller and AutoFDO flag interactions are close; object selection must be deliberate.

## Test/build signals
Propeller builds should show basic-block-section compile flags and linker symbol-order/profile flags, with ThinLTO plugin options when applicable.

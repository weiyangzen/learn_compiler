# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_interface.h

## Purpose
`odm_interface.h` provides macro indirection for selecting ODM register and bit definitions, currently hardwired to the 11n namespace.

## Important APIs/Data Structures
- `_reg_11N(name)` expands to `ODM_REG_<name>_11N`.
- `_bit_11N(name)` expands to `ODM_BIT_<name>_11N`.
- `_cat(name, func)` selects the 11n expansion.
- `ODM_REG(name)` and `ODM_BIT(name)` are the public macros used by ODM code.

## Control Flow
There is no runtime flow. Preprocessor expansion maps abstract register names like `ODM_REG(IGI_A)` to concrete constants like `ODM_REG_IGI_A_11N`.

## Dependencies
It depends on register and bit symbols declared in `odm_RegDefine11N.h`.

## Integration Points
All ODM modules that use `ODM_REG()`/`ODM_BIT()` depend on this file through `odm_precomp.h`. It allows the implementation to use abstract names while retaining 11n-specific constants.

## Risks
The abstraction is compile-time only and currently always selects 11n; adding another IC family requires changes here or new macro paths. Missing register definitions produce preprocessor/compiler errors that can be cryptic.

## Test/Build Signals
Build is the main signal: any missing or misspelled abstract register name fails compilation. Runtime signals are indirect through the modules using expanded addresses.
